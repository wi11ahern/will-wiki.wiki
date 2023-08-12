# Required IAM Permissions for Using AWS CDK

## Overview
AWS CDK v2, or commonly just referred to as CDK, primarily delegates deployment responsibilities to a set of IAM roles that are provisioned when an account is "bootstrapped" for a particular AWS environment. 

Before we continue, let's unpack what an environment is and what bootstrapping means in the context of the CDK. 

An **environment** is the combination of an AWS account and a region. As an example, if our account ID is `012345678901` and we solely want to operate within `us-east-1`, the environment we want to use the AWS CDK in is logically contained within the `us-east-1` region, specifically for the `012345678901` AWS account.

In order to use the CDK in an AWS environment, the environment must be **bootstrapped**. Bootstrapping an environment entails deploying a CloudFormation stack that contains infrastructure primarily to enable the functionality of normal CDK operations. This mean that every environment that you want to use the CDK in **must be bootstrapped at least once**.

## 📜 Required, Non-Bootstrap-Managed IAM Permissions
CDK uses a combination of roles to perform  deployments. Even though these roles each have their own IAM policies, the IAM identity that is initiating the CDK deployment must be able to _assume_ the roles and perform the following CloudFormation and S3 actions:
* cloudformation:DescribeStacks
* cloudformation:CreateChangeSet
* cloudformation:DescribeChangeSet
* cloudformation:ExecuteChangeSet
* cloudformation:DescribeStackEvents
* cloudformation:DeleteChangeSet
* cloudformation:GetTemplate
* s3:*Object
* s3:ListBucket
* s3:GetBucketLocation

