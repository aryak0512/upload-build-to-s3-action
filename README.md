# Upload build to AWS S3

A Docker-based GitHub Action that uploads every file in a build folder (recursively) to an AWS S3 bucket.

Each file is stored at the bucket root using its path relative to the folder. For example, with `folder: lib/build/libs`, the file `lib/build/libs/lib.jar` is uploaded as `lib.jar`.

## Inputs

| Name     | Required | Description                |
|----------|----------|----------------------------|
| `bucket` | Yes      | Name of the AWS bucket.    |
| `region` | Yes      | AWS region of the bucket.  |
| `folder` | Yes      | The build folder path.     |

## Credentials

AWS credentials are not action inputs. Pass them as environment variables from GitHub secrets:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

The IAM user needs `s3:PutObject` on the bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

## Usage

```yaml
jobs:
  upload:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: 'Build the project'
        run: gradle :lib:clean assemble

      - name: 'Upload build to AWS S3'
        uses: aryak0512/upload-build-to-s3-action@v1
        with:
          bucket: my-bucket
          region: ap-south-1
          folder: lib/build/libs
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

## Notes

- Runs on Linux runners only (`ubuntu-latest`), since Docker container actions are not supported on macOS or Windows runners.
- Files with the same name in the bucket are overwritten.
- The step fails if the folder does not exist.
- Keep the bucket private. Block Public Access can stay on, because uploads use IAM credentials.

## Files

- `action.yml`: action metadata and inputs
- `Dockerfile`: builds the container image
- `upload.py`: the upload script
- `requirements.txt`: Python dependencies (`boto3`)
