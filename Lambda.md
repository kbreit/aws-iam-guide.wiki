Lambda can integrate with the following services with policies.

### CloudWatch
Required:
* logs:CreateLogGroup
* logs:CreateLogStream
* logs:PutLogEvents
```
{
    "Version": "2012-10-17",
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": [
                *
            ]
        }
    ]
}
```