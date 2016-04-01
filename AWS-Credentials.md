## Credentials
### Amazon AWS Credentials
AWS EC2 and CloudFormation require credentials and a private key, here are the 5 pieces of information required to proceed.

AWS_ACCESS_KEY_ID & AWS_SECRET_ACCESS_KEY: see [here](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSGettingStartedGuide/AWSCredentials.html) for information on how to retrieve this.

AWS_REGION: see [here](http://docs.aws.amazon.com/general/latest/gr/rande.html) for information on how to retrieve this

ASW_KEYPAIR: see [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) from information on how to create a keypair, all that is required is the name of the keypair you would like to use.

AWS_KMS_KEY: see [here](http://docs.aws.amazon.com/kms/latest/developerguide/overview.html) for information on how to retrieve this, or after setting up the access_key_id, secret_access_key, keypair and region variables, you can use the following command to generate a new KMS key, listed as "Arn" in the example below:

Command:
```
aws kms --region=$AWS_REGION create-key --description="kube-aws assets"
```
Results:
```
{
    "KeyMetadata": {
        "CreationDate": 1458235139.724,
        "KeyState": "Enabled",
        "Arn": "arn:aws:kms:us-west-1:xxxxxxxxx:key/xxxxxxxxxxxxxxxxxxx",
        "AWSAccountId": "xxxxxxxxxxxxx",
        "Enabled": true,
        "KeyUsage": "ENCRYPT_DECRYPT",
        "KeyId": "xxxxxxxxx",
        "Description": "kube-aws assets"
    }
}
```