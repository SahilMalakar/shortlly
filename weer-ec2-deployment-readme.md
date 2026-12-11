# Shortly --- EC2 Production Deployment

This README records the deployment work completed so far for the Shortly
URL shortener on an AWS EC2 Ubuntu instance.

> **Current checkpoint:** Shortly is running under PM2. Production
> configuration was retrieved from AWS Systems Manager Parameter Store,
> and PostgreSQL connectivity was confirmed. External browser access,
> PM2 reboot persistence, and HTTPS remain to be verified or configured.

## 1. Deployment overview

Component Configuration

---

Application Shortly
Runtime Node.js
Process manager PM2
Application port `2080`
Database PostgreSQL (`Shortly`)
Background worker Janitor
Configuration source AWS Systems Manager Parameter Store
AWS Region `ap-southeast-2`
EC2 OS / architecture Ubuntu / ARM64 (`aarch64`)
Repository `~/Shortly`

PM2 launches two `Shortly` instances in cluster mode and one `janitor`
process in fork mode.

## 2. EC2 IAM role

An EC2 IAM role named `ShortlyEC2Role` was created and attached to the
instance. Its trust relationship allows the EC2 service to assume the
role. An inline policy named `ShortlyEC2RolePolicy` grants access to read
Shortly's production SSM parameters.

The policy action and resource pattern used were:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadShortlyParameters",
      "Effect": "Allow",
      "Action": ["ssm:GetParametersByPath"],
      "Resource": "arn:aws:ssm:ap-southeast-2:<AWS_ACCOUNT_ID>:parameter/Shortly/prod/*"
    }
  ]
}
```

Replace `<AWS_ACCOUNT_ID>` with the AWS account ID if recreating the
policy. Do not store credentials or secret values in this README.

The role was verified from EC2 using:

```bash
aws sts get-caller-identity
```

The returned assumed-role identity confirmed that the instance was using
`ShortlyEC2Role`. Use the EC2 instance role for AWS access; do not copy
local WSL or Windows AWS credentials onto the instance.

## 3. AWS Systems Manager Parameter Store

Production parameters are stored under:

```text
/Shortly/prod/
```

The EC2 instance successfully retrieved **22 parameters**. They include
application configuration, PostgreSQL and Redis settings, domain and
port settings, feature flags, and sensitive values such as OAuth and
token secrets. Some parameters are `SecureString`.

List parameter names without printing values:

```bash
aws ssm get-parameters-by-path \
  --path "/Shortly/prod/" \
  --recursive \
  --with-decryption \
  --region ap-southeast-2 \
  --query "Parameters[].Name" \
  --output table
```

Retrieve the parameters as JSON (this response contains decrypted
secrets, so do not paste it into shared logs or chats):

```bash
aws ssm get-parameters-by-path \
  --path "/Shortly/prod/" \
  --recursive \
  --with-decryption \
  --region ap-southeast-2 \
  --output json
```

## 4. Install `jq`

`jq` is used by the environment loader to parse the AWS CLI JSON
response.

```bash
sudo apt update
sudo apt install -y jq
jq --version
```

Installation and availability of `jq` were confirmed during the
successful production startup.

## 5. Environment loader: `packages/server/env.sh`

The environment loader selects a configuration source and then executes
the requested command.

Supported modes:

- **Production:** retrieve variables from AWS SSM.
- **Development:** load variables from `packages/server/.env`.
- **Docker:** use variables injected by Docker Compose when
  `DOCKER=true`.

For this EC2 deployment, the script was changed so production is the
default environment rather than development. This allows the production
startup to work without depending on a local `.env` file.

Production settings used by the loader:

```text
AWS Region: ap-southeast-2
SSM path:   /Shortly/prod/
```

The loader checks for the AWS CLI and `jq`, retrieves parameters with
decryption, exports them to the process environment, and executes the
supplied command.

Successful loader output included:

```text
[INFO] Application environment: production
[PRODUCTION] Loading configuration from AWS SSM...
[SUCCESS] AWS CLI found.
[SUCCESS] jq found.
[AWS] Requesting parameters from AWS SSM...
[SUCCESS] Retrieved 22 parameters from AWS SSM.
[ENV] Exporting SSM parameters as environment variables...
[SUCCESS] Production environment variables loaded.
```

### Environment inheritance

The loader exports the fetched variables before executing PM2. The PM2
process inherits the environment passed to it, and its application
processes inherit the relevant environment when launched.

### Configuration precautions

- Keep `.env` files and secret values out of Git and shared
  documentation.
- Never print decrypted SSM values in logs.
- Ensure SSM parameter names match the environment variable names
  expected by the application.
- Add new SSM parameters when new production configuration is
  required.
- The `.env` file existed earlier in `packages/server`; the later
  startup succeeded using production SSM configuration without relying
  on it.

## 6. PostgreSQL connectivity

The application connected successfully to the PostgreSQL database named
`Shortly`.

The application logs showed:

```text
[postgres] connected successfully to Shortly
```

Database connection settings are supplied through SSM. Do not expose
PostgreSQL publicly; use an SSH tunnel or another secure administrative
path when database access is required.

## 7. Start the application with PM2

The application was started from the repository root:

```bash
cd ~/Shortly
yarn start
```

The root package script runs the server production script, which
invokes:

```bash
./env.sh pm2 start ecosystem.config.cjs
```

The environment loader retrieves production configuration from SSM
before PM2 starts.

### Check PM2 processes

```bash
pm2 status
```

The successful startup showed:

Process Instances Mode Status

---

`Shortly` 2 Cluster Online
`janitor` 1 Fork Online

### View logs

```bash
pm2 logs
```

Useful focused log commands:

```bash
pm2 logs Shortly --err
pm2 logs janitor
```

The application logs confirmed:

```text
Server is on port 2080
[postgres] connected successfully to Shortly
```

The displayed PM2 error logs were empty at the time of inspection.

## 8. Completed work checklist

- [x] Created and attached the `ShortlyEC2Role` EC2 role.
- [x] Granted the role SSM parameter read access.
- [x] Verified the assumed IAM role from EC2.
- [x] Installed AWS CLI on EC2.
- [x] Installed `jq`.
- [x] Retrieved 22 production parameters from SSM.
- [x] Configured `env.sh` to default to production on EC2.
- [x] Loaded production variables from SSM successfully.
- [x] Started PM2.
- [x] Started two `Shortly` cluster instances.
- [x] Started one `janitor` process.
- [x] Confirmed all three PM2 processes were online.
- [x] Confirmed PostgreSQL connectivity.
- [x] Confirmed the application reported listening on port `2080`.
- [ ] Verify the HTTP response locally from EC2.
- [ ] Verify access from an external browser.
- [ ] Configure PM2 startup persistence after EC2 reboot.
- [ ] Configure HTTPS and a domain/reverse proxy, if required.

## 9. Next steps

### 9.1 Test the application from EC2

```bash
curl -I http://localhost:2080
```

This tests the HTTP listener locally on the instance.

### 9.2 Test external access

Open the EC2 public IP in a browser:

```text
http://<EC2_PUBLIC_IP>:2080
```

If local access works but external access does not, inspect the EC2
security group's inbound rules. Permit TCP `2080` only from the intended
client IP range. Do not leave broad internet access enabled unless it is
intentional.

### 9.3 Configure PM2 to start after reboot

PM2 is running now, but reboot persistence has not yet been configured
or verified. Once the deployment is stable, run:

```bash
pm2 startup
```

Execute the privileged command printed by PM2, then save the process
list:

```bash
pm2 save
```

Verify this during a planned reboot.

### 9.4 HTTPS

The application currently reports an HTTP listener on port `2080`. HTTPS
and reverse-proxy configuration have not yet been verified. For
production traffic, plan to terminate TLS using a reverse proxy such as
Nginx or another suitable edge service.

## 10. Useful commands

---

Task Command

---

Enter repository `cd ~/Shortly`

Start application `yarn start`

Check PM2 `pm2 status`

Follow all logs `pm2 logs`

Restart PM2 processes `pm2 restart all`

Stop PM2 processes `pm2 stop all`

Test local HTTP `curl -I http://localhost:2080`

List SSM parameter names `aws ssm get-parameters-by-path --path "/Shortly/prod/" --recursive --region ap-southeast-2 --query "Parameters[].Name" --output table`

---

## 11. Security reminders

1.  Never commit `.env`, passwords, OAuth secrets, cookie keys, token
    secrets, or decrypted SSM output.
2.  Use the EC2 IAM role instead of hardcoded AWS access keys.
3.  Keep PostgreSQL and Redis ports private.
4.  Restrict inbound application traffic to the intended sources.
5.  Use HTTPS for production traffic.
6.  Rotate credentials if they have been exposed in chat, screenshots,
    terminal recordings, or source control, then update the
    corresponding SSM parameters.

---

**Deployment checkpoint:** Shortly is running on EC2 under PM2 with
production configuration loaded from AWS Systems Manager Parameter
Store. PostgreSQL connectivity is confirmed. External access, PM2 reboot
persistence, and HTTPS are remaining tasks.
