# Black-box testing a service from its API model

My [AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html) testing found 42 behavioral differences between the emulator and AWS in about a month. The method scales because the API's own service model does the heavy lifting.

## The method

1. **Start with hand-written probes** for the services most people use, with boto3 and the AWS CLI. They teach you what a realistic request looks like and which errors matter.
2. **Generate cases from the model.** Each API's service model states its constraints: length, range, pattern, enum, list size and required members. A generator reads them, builds a valid request, then breaks exactly one member, so any acceptance is a difference.
3. **Keep one invalid member per request.** If a request has two faults you cannot tell which one the service should have caught.
4. **Run against about 290 services**, and review only the cases that were accepted when they should have been refused.
5. **Triage by hand.** A flagged case is a candidate. Check the documentation for the expected behavior before you call it a bug.

## Writing reports people can act on

- Name the operation and show the exact CLI or boto3 commands against a freshly started emulator.
- Say what AWS documents as the expected behavior, with the link.
- State the emulator version you checked.
- Search for duplicates first, and check the issue still reproduces on the newest release before filing.
- Retest fixes and close the issues that are fixed.

## Be clear about what you compared

My expected behavior comes from AWS documentation and the API models, not from a live AWS account. Say so in the report, so maintainers know how much weight a finding carries.

## Reuse the idea

The same approach works for any service that publishes a schema: an OpenAPI document, a protobuf, a GraphQL schema. Generate valid requests, break one constraint at a time, and watch what the service accepts.

See also my [aws-emulator-samples](https://github.com/manojkhanwalkar/aws-emulator-samples) and the issues on [aws/aws-emulator](https://github.com/aws/aws-emulator/issues?q=is%3Aissue+author%3Amanojkhanwalkar).
