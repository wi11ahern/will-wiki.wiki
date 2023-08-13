# AWS CLI: STS

## Synopsis

Security Token Service (STS) enables you to request temporary, limited-privilege credentials for users. For more information about using this service, see [Temporary Security Credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html) .

[CLI Reference: STS](https://docs.aws.amazon.com/cli/latest/reference/sts/) 

## Options

```bash
aws sts [options]
```
- `decode-authorization-message`: Decode an encoded AWS authorization request message.
  - `--encoded-message`: The encoded message string returned in the request response.
- `get-caller-identity`: Returns details about the current IAM identity.

## Usage

### Decode authorization message

```bash
aws sts decode-authorization-message --encoded-message <value>
```

### Confirm what IAM identity you are authenticated as

```bash
aws sts get-caller-identity
```