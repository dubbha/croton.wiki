# Environment & Deployment

## Deployment process

### Preparation stage

- Install `aws cli` to your local machine (see docs [here](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html)).

- Configure `aws cli` (details [here](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)).

- Create `envVariables.json` file in the following format:

```
{
    "POSTGRES_PASSWORD": "password_for_existing_postgres_db",
    "POSTGRES_DB": "db_name",
    "POSTGRES_USER": "master_user_name",
    "POSTGRES_HOST": "host_for_existing_postgres_db",
    "POSTGRES_PORT": "5432",
    "PORT": "3000"
}
```

- Make sure there is no `crotonLambda` or `crotonLambda-executor` in the `Lambda` section of your IAM user. Delete if they are exist.

### Deployment stage

#### Deploys your code to AWS

- `server:deploy`

#### Set up policies

- Go to the IAM account.

- Find the `crotonLambda-executor` role.

- Set-up following policies: 
> `AmazonRDSFullAccess`,
> `AWSLambdaFullAccess`,
> `IAMFullAccess`,
> `AmazonAPIGatewayAdministrator`,
> `AWSLambdaVPCAccessExecutionRole`

- Check out the `claudia.json` file. Make sure it looks like this:

```
{
  "lambda": {
    "role": "crotonLambda-executor",
    "name": "crotonLambda",
    "region": "us-east-1"
  },
  "api": {
    "id": "1234567890"
  }
}
```

- The root endpoint is composed like this:
`https://${api.id}.execute-api.${lambda.region}.amazonaws.com/latest`,
in this case it would be `https://1234567890.execute-api.us-east-1.amazonaws.com/latest`
