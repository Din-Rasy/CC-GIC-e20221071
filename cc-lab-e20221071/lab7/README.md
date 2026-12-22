# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** Din Rasy
- **Student ID:** e20221071
- **Learner Lab user name:** voclabs/user5571528=DIN_RASY
- **Date completed:** December 22, 2026

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. **`Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?**
   The `Fruits` table uses a **composite primary key** made of a partition key (`Name`) and a sort key (`Color`). In DynamoDB, the combination of both keys must be unique—not the partition key alone. Because `Apple / Red` and `Apple / Green` have different sort keys, DynamoDB treats them as two distinct items.

2. **Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.**
   DynamoDB's HTTP API uses an RPC-style design where API actions like `GetItem` and `PutItem` are called via `POST` requests with a JSON request body containing the table name and key/item attributes. Even though clients send an HTTP `GET` to API Gateway, API Gateway translates it into a `POST` request to DynamoDB's `GetItem` action.

3. **What does a mapping template do? Use your GET template as the example: where does each value come from?**
   A mapping template (written in Apache Velocity Template Language / VTL) transforms the incoming client request into the exact JSON format that the backend AWS service expects. In the `GET` template:
   - `"TableName": "Fruits"` is hardcoded directly in the template.
   - `"Name": { "S": "$input.params('name')" }` comes from the `{name}` URL path parameter (`method.request.path.name`).
   - `"Color": { "S": "$input.params('color')" }` comes from the `color` URL query string parameter (`method.request.querystring.color`).

4. **What happened when you called `GET /fruit/Apple` without the `color` parameter? Why?**
   The request fails (returns an error / missing parameter response or DynamoDB `ValidationException`) because the `Fruits` table requires **both** the partition key (`Name`) and the sort key (`Color`) for a `GetItem` operation, and `color` was configured as a required query string parameter in the Method Request.

5. **This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.**
   - **Advantage:** Lower latency, lower cost, and less operational overhead because there is no server to manage and no Lambda cold start or extra compute billing.
   - **Limit:** Harder to maintain complex business logic, data validation, or custom error handling because VTL mapping templates are much less flexible and harder to debug than standard programming languages in Lambda.

## Problems and how I solved them (optional)

- **`Access denied to iam:PassRole` when creating API Gateway methods:** I initially pasted my temporary session ARN (`voclabs/user5571528=DIN_RASY`) into the Execution role field instead of the IAM role ARN. Replacing it with `arn:aws:iam::195513383627:role/LabRole` resolved the error.
- **Wrong mapping for the `color` parameter in `GET /fruit/{name}`:** `color` was initially mapped from `method.request.path.name` instead of `method.request.querystring.color`. Updating the mapping in Integration Request and redeploying to `v1` fixed it.
- **`ValidationException` (`item` and `tableName` must not be null) on `POST /fruit`:** When running `add_fruit.py`, DynamoDB rejected the request because the `POST /fruit` mapping template was not yet configured and deployed. Adding the `PutItem` VTL mapping template and redeploying stage `v1` fixed the issue.

## AI note (optional)

An AI assistant helped identify the `Access denied to iam:PassRole` error, the incorrect `color` mapping, and the `ValidationException` on `POST /fruit`. After updating the API configuration and redeploying to stage `v1`, I ran `get_fruit.py` and `add_fruit.py` in CloudShell.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.