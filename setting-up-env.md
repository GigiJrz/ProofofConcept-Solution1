
Architecture: ![alt text](image.png)

Here's the sandbox build, in order.

## Naming/CIDR reference

| Resource | CIDR |
|---|---|
| App VPC | 10.0.0.0/16 |
| App VPC – private subnet (EC2) | 10.0.1.0/24 |
| App VPC – TGW attachment subnet | 10.0.2.0/28 |
| Egress VPC (simulated) | 10.1.0.0/16 |
| Egress VPC – public subnet (NAT) | 10.1.1.0/24 |
| Egress VPC – TGW attachment subnet | 10.1.2.0/28 |

Put everything in the same AZ for the sandbox to keep it simple.

## Phase 1 — Build the "Egress VPC" (simulates the other account)

1. **VPC console → Create VPC** → VPC only → name `egress-vpc`, CIDR `10.1.0.0/16`.
2. **Subnets** → create `egress-public-subnet` (10.1.1.0/24) and `egress-tgw-subnet` (10.1.2.0/28), both in the same AZ.
3. **Internet Gateway** → create, name `egress-igw`, attach it to `egress-vpc`.
4. **NAT Gateway** → create in `egress-public-subnet`, allocate a new Elastic IP for it.
5. **Route tables**:
   - `egress-public-rt`: routes `0.0.0.0/0 → egress-igw`. Associate with `egress-public-subnet`.
   - `egress-tgw-rt`: routes `0.0.0.0/0 → NAT Gateway`. Associate with `egress-tgw-subnet`.

## Phase 2 — Build the App VPC

1. **Create VPC** `app-vpc`, CIDR `10.0.0.0/16`.
2. **Internet Gateway** → create `app-igw`, attach to `app-vpc` — but don't add it to any route table yet (or ever). This exists only to satisfy CloudFront's VPC origin requirement.
3. **Subnets** → `app-private-subnet` (10.0.1.0/24) and `app-tgw-subnet` (10.0.2.0/28).
4. Leave route tables as default for now — you'll add TGW routes in Phase 4 once the TGW attachment exists.

## Phase 3 — Create the "predefined" Transit Gateway and attachments

1. **VPC console → Transit Gateways → Create Transit Gateway.** Name `sandbox-tgw`. Leave default route table association and propagation **enabled** — simplest for a sandbox hub.
2. **Transit Gateway Attachments → Create attachment**:
   - Name `app-vpc-attachment`, attachment type VPC, select `app-vpc`, select `app-tgw-subnet`.
   - Name `egress-vpc-attachment`, attachment type VPC, select `egress-vpc`, select `egress-tgw-subnet`.
3. Wait for both attachments to reach **Available**.
4. **Transit Gateway Route Tables → default route table → Create static route**: destination `0.0.0.0/0` → target `egress-vpc-attachment`. (The two VPC CIDRs propagate automatically since propagation is on.)

## Phase 4 — Wire up route tables now that the TGW attachment exists

1. **App VPC** — edit (or create) `app-private-rt`, add route `0.0.0.0/0 → Transit Gateway (sandbox-tgw)`. Associate with `app-private-subnet`.
2. `app-tgw-rt` for `app-tgw-subnet` needs no extra routes — local only.
3. **Egress VPC** — edit `egress-public-rt` (the one with the NAT Gateway), add route `10.0.0.0/16 → egress-vpc-attachment`. This is what routes NAT return traffic back toward the app VPC.

## Phase 5 — Launch the placeholder website
----------------------------------------------
### Phase 5.2 - Upload website to S3 bucket
1. Create S3 bucket with the name: `my-laptop-html-bucket-2026`
2. Upload: index.html
-------
1. **EC2 console → Launch instance.** Name `sandbox-web`, Amazon Linux 2023, `t3.micro`.
2. Network settings: VPC = `app-vpc`, subnet = `app-private-subnet`, auto-assign public IP = **disabled**.
3. Security group `sandbox-web-sg`: for now allow inbound TCP 80 from anywhere — you'll lock this down in Phase 6.
4. IAM instance profile: attach a role with `AmazonSSMManagedInstanceCore` and `S3FullAccess` so you can connect via Session Manager without SSH or a bastion. And so the EC2 instace can get the dummy web app for the testing environment.
5. User data: (This is including the config for the backend of the web app. Purpose: Upload images to S3 bucket, part of test for S3 gateway)
```bash
#!/bin/bash
set -e

# Update system
dnf update -y

# Install Node.js 20
dnf install -y nodejs npm

# Create project directory
mkdir -p /home/ec2-user/app
cd /home/ec2-user/app

# Download the index.html from your S3 bucket
aws s3 cp s3://my-laptop-html-bucket-2026/index.html ./index.html

# Create package.json
cat > package.json << 'EOF'
{
  "name": "image-upload-app",
  "version": "1.0.0",
  "main": "server.js",
  "dependencies": {
    "express": "^4.19.2",
    "multer": "^1.4.5-lts.1",
    "@aws-sdk/client-s3": "^3.600.0",
    "uuid": "^9.0.1"
  }
}
EOF

# Install dependencies
npm install

# Create the backend server
cat > server.js << 'EOF'
const express = require('express');
const multer = require('multer');
const { S3Client, PutObjectCommand } = require('@aws-sdk/client-s3');
const { v4: uuidv4 } = require('uuid');
const path = require('path');

const app = express();
const upload = multer({ storage: multer.memoryStorage() });
const s3 = new S3Client({ region: process.env.AWS_REGION || 'us-east-1' });

const BUCKET = 'my-app-images-2026';   // ← CHANGE THIS to your images bucket name

// Serve the HTML file
app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'index.html'));
});

// Handle image upload
app.post('/upload', upload.single('image'), async (req, res) => {
  try {
    if (!req.file) {
      return res.status(400).json({ error: 'No file uploaded' });
    }

    const key = `uploads/${uuidv4()}-${req.file.originalname}`;

    await s3.send(new PutObjectCommand({
      Bucket: BUCKET,
      Key: key,
      Body: req.file.buffer,
      ContentType: req.file.mimetype
    }));

    res.json({
      message: 'Upload successful',
      key: key
    });
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: 'Upload failed' });
  }
});

app.listen(80, () => {
  console.log('Server running on port 80');
});
EOF

# Start the server (and keep it running after reboot)
cat > /etc/systemd/system/image-upload.service << 'EOF'
[Unit]
Description=Image Upload Node App
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/home/ec2-user/app
ExecStart=/usr/bin/node server.js
Restart=always

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable image-upload
systemctl start image-upload
```
6. Launch. Once running, note its private IP/instance ID.

## Phase 6 — Create the CloudFront VPC origin

1. **CloudFront console → VPC origins → Create VPC origin.**
2. Name `sandbox-web-vpc-origin`, Origin ARN = your EC2 instance's ARN, Protocol = HTTP only, Port 80.
3. Create it — this takes up to ~15 minutes to reach **Deployed**.
4. Back in EC2, edit `sandbox-web-sg`: replace the "anywhere" rule with inbound TCP 80 from the AWS-managed prefix list `com.amazonaws.global.cloudfront.origin-facing`, so only CloudFront can reach the instance.

## Phase 7 — Create the CloudFront distribution

1. **CloudFront console → Distributions → Create distribution.**
2. Origin domain: select the VPC origin you just created.
3. Viewer protocol policy: Redirect HTTP to HTTPS (CloudFront's default `*.cloudfront.net` cert covers this).
4. Leave caching/WAF at defaults for the sandbox — skip WAF unless you want to test it too.
5. Create, wait for status **Deployed** (5–15 min).


# Adding an S3 gateway for EC2 instance

1. Create a test S3 bucketS3 console → Create bucket. Name it `my-app-images-2026`, same region as your VPC, keep Block all public access enabled. This stands in for your real application bucket.

3. Create the Gateway endpointVPC console → Endpoints → Create endpoint. Service category: AWS services. In the service name search, filter by Type = Gateway and select com.amazonaws.<your-region>.s3. VPC: app-vpc. Route tables: check the box for app-private-rt only — that's the route table associated with the private subnet where your EC2 instance lives. Policy: leave as Full access for the sandbox. Click Create endpoint.

4. Confirm the route table updatedVPC console → Route tables → app-private-rt → Routes tab. You should now see a new entry: destination is an S3 prefix list (starts with pl-, not a CIDR), target is the endpoint ID (vpce-...). This route is more specific than your 0.0.0.0/0 → TGW default route, so AWS automatically prefers it for S3 traffic — no conflict with the TGW setup.

5. Optional: lock the bucket to the endpointTo mirror a real compliance setup, add a bucket policy that denies access unless it comes through this specific endpoint. In the bucket's Permissions tab → Bucket policy, add a statement with Effect: Deny, Principal: *, Action: s3:*, Resource: the bucket and its objects, and a Condition of StringNotEquals on aws:sourceVpce matching your endpoint ID (vpce-...). This proves the endpoint is actually the path being used, not just available as one option.








# CloudFormation Version

1. Look up the one value you need before deployingThe template has one required parameter: the CloudFront origin-facing prefix list ID, which is specific to your account/partition. Run: aws ec2 describe-managed-prefix-lists --query "PrefixLists[?PrefixListName=='com.amazonaws.global.cloudfront.origin-facing'].PrefixListId" --output text — copy the pl-xxxxxxxx value it returns.

2. Deploy the stackFrom the folder with the template, run: aws cloudformation deploy --template-file sandbox-tgw-cloudfront-v2.yaml --stack-name sandbox-tgw-cloudfront --parameter-overrides CloudFrontOriginPrefixListId=pl-xxxxxxxx --capabilities CAPABILITY_IAM. The --capabilities flag is required because the template creates an IAM role — CloudFormation makes you explicitly acknowledge that before it'll create IAM resources, as a safety check.

3. Watch it provisionThe command will sit and wait — that's normal, don't ctrl-C it. Behind the scenes CloudFormation is creating ~30 resources in dependency order (VPCs before subnets, subnets before the TGW attachments, etc). If you want to watch it happen visually, open the CloudFormation console in another tab → Stacks → sandbox-tgw-cloudfront → Events tab, which lists each resource as it starts and completes. Total time is usually 10–20 minutes, mostly waiting on the NAT Gateway and CloudFront distribution. If something fails partway through, CloudFormation automatically rolls back and deletes everything it already created — you won't be left with a half-built mess to clean up manually.

4. Grab the outputs and upload your HTML fileOnce the CLI command returns (or the console shows CREATE_COMPLETE), get the generated bucket name: aws cloudformation describe-stacks --stack-name sandbox-tgw-cloudfront --query "Stacks[0].Outputs" --output table — this prints all the outputs, including HtmlBucketName. Then upload: aws s3 cp ./index.html s3://<the-bucket-name-from-above>/index.html. Within about 15 seconds the EC2 instance's retry loop picks it up and starts the app.


Discount codes
COMEBACK60

 SAVEPS50

 NEWSKILLS50

  ruchi-kaushik@pluralsight.com