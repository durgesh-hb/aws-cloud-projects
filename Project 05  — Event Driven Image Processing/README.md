# AWS Event-Driven Image Processing System

A serverless image processing application built using **AWS S3, AWS Lambda (Java 21), and Amazon SES**. It automatically resizes uploaded images, stores the processed images in S3, and sends them as email attachments.

## Architecture

## Architecture photo

![AWS Event-Driven Image Processing Architecture](./screenshots/architecture.png)

## AWS Services & Technologies

| Service / Technology | Purpose |
|---|---|
| Amazon S3 | Stores original and resized images |
| AWS Lambda | Automatically processes uploaded images |
| Amazon SES | Sends resized images as email attachments |
| AWS IAM | Manages Lambda permissions |
| Amazon CloudWatch | Monitors execution and errors |
| Java 21 | Image processing |
| Maven | Build and packaging |
| Thumbnailator | Image resizing |
| Java ImageIO | Image decoding and subsampling |

## How It Works

1. Upload an image to the S3 `uploads/` folder.
2. S3 triggers Lambda through an ObjectCreated event.
3. Lambda downloads the original image.
4. Java ImageIO decodes the image using source subsampling to reduce memory usage.
5. Thumbnailator resizes the image to fit within 300 × 300 pixels.
6. The processed image is uploaded to the S3 `resized/` folder.
7. Amazon SES sends an email with the resized image attached.
8. CloudWatch records execution logs.

## Image Processing

- Supports JPG, JPEG, and PNG images.
- Maximum output dimensions: **300 × 300 pixels**.
- Preserves the original aspect ratio. For example, a 16:9 image can be resized to 300 × 169 pixels rather than being stretched into a square.
- Uses Java ImageIO source subsampling to reduce memory consumption when processing large images.

## AWS Configuration

### Amazon S3

- Created a private S3 bucket.
- Created `uploads/` and `resized/` folders.
- Configured S3 ObjectCreated event notifications with the `uploads/` prefix to avoid recursive processing.

### AWS Lambda

| Configuration | Value |
|---|---|
| Runtime | Java 21 |
| Architecture | x86_64 |
| Memory | 2048 MB |
| Timeout | 1 minute |
| Handler | `com.aws.imageresizer.ImageResizerHandler::handleRequest` |

### Environment Variables

| Variable | Purpose |
|---|---|
| `BUCKET_NAME` | S3 bucket name |
| `SENDER_EMAIL` | Verified SES sender |
| `RECIPIENT_EMAIL` | Email recipient |

### Amazon SES

- Verified sender email identity.
- Used the `SendRawEmail` API.
- Created a MIME multipart email with a Base64-encoded image attachment.
- Tested email delivery using verified identities in the SES sandbox.

## Challenges & Solutions

### 1. Java Heap Space Error

**Problem:** Processing a large PNG image caused `java.lang.OutOfMemoryError: Java heap space`. 

During testing with a large PNG image, the Lambda function encountered a Java heap space error while decoding and resizing the image.

**Solution:**

- Increased Lambda memory to 2048 MB.
- Implemented Java ImageIO source subsampling before image resizing.
- Used Thumbnailator to resize the decoded image.

<img src="screenshots/outofspace.png" width="85%" alt="error">

### 2. Large Image Dimensions

**Problem:** An image measuring 10,939 × 9,891 pixels exceeded the initial 100-million-pixel safety limit.

**Solution:**

- Increased the configured pixel limit to 150 million pixels.
- Retained source subsampling to reduce memory consumption.

<img src="screenshots/dimensionError.png" width="85%" alt="error">


### 3. Email Attachments

**Problem:** A basic email notification could not fulfil the requirement of sending the actual processed image.

**Solution:**

- Implemented MIME multipart email using Amazon SES `SendRawEmail`.
- Attached the resized image to the email.

## Testing & Results

- Successfully tested JPG image processing.
- Initially encountered memory errors while processing a large PNG.
- Resolved the issue through memory configuration and image subsampling.
- Successfully processed PNG images after adjusting the pixel limit.
- Verified resized images in the S3 `resized/` folder.
- Confirmed successful email delivery with image attachments.
- Used CloudWatch logs to monitor and troubleshoot executions.

## Screenshots

### 1. S3 Bucket Structure

<img src="screenshots/s3.png" width="85%" alt="error">

### 2. Original Uploaded Images

<img src="screenshots/uplods_two_files.png" width="85%" alt="error">

### 3. Resized Images

<img src="screenshots/test2.png" width="85%" alt="error">

### 4. Lambda Configuration

<img src="screenshots/lambda.png" width="85%" alt="error">

### 5. IAM Permissions

<img src="screenshots/3_permissions.png" width="85%" alt="error">

### 6. CloudWatch Execution Logs

<img src="screenshots/log.png" width="85%" alt="error">

### 7. Email with Resized Image Attachment

<img src="screenshots/mail_received.png" width="85%" alt="error">

### 8. Output

<img src="screenshots/output.png" width="85%" alt="error">


## Key Learnings

- Building event-driven serverless applications.
- Integrating AWS S3, Lambda, IAM, and SES.
- Developing Java-based AWS Lambda functions.
- Handling large images and optimizing memory consumption.
- Sending email attachments using Amazon SES.
- Debugging AWS applications using CloudWatch.

## Future Improvements

- Configure SPF, DKIM, and DMARC for better email deliverability.
- Move Amazon SES out of sandbox for production email delivery.
- Add support for more image formats.
- Implement automated build and deployment using GitHub Actions.

---

**Author:** Durgesh Gowda HB
