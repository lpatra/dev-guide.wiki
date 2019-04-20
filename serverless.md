# Index
1. [Install Serverless](#install-serverless)
2. [Create new project](#create-new-project)
3. [Test locally](#install-serverless)
4. [Deploy to AWS](#install-serverless)
5. [Remove from aws](#install-serverless)
5. [Plugins](#plugins)

---
#### Install `serverless`
```bash
npm install -g serverless
```

#### Check serverless is installed with either one of the following comands
```bash
serverless --version
sls -v
```

---

#### Create new project
- create a project by name `my-service`
```bash
sls create --template aws-nodejs --path my-service
```


#### Set up creds
```bash
export AWS_ACCESS_KEY_ID=<your-key-here>
export AWS_SECRET_ACCESS_KEY=<your-secret-key-here>
```

#### Test the lambda function locally
```bash
sls invoke local -f FUNCTION_NAME [-d EVENT_DATA]

# Example
sls invoke local -f hello -d '{\"name\": \"James Bond!\"}'
```

---

#### Deploy to aws
- credentials should be set
```bash
sls deploy
```
- to override `stage`
```bash
sls deploy --stage prod
```
- deploy just function `hello`
```bash
sls deploy -f hello
```

---

#### Remove from AWS
```bash
sls remove
```

---

## Plugins
```bash
...
```