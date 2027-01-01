# AI-Based Laboratory Sample Date Validation

## Overview

This project demonstrates an AI-assisted image-processing approach for validating date information displayed on laboratory sample labels.

In laboratory environments, samples often need to be tested within a specific time window — after their maturity date but before their expiry date. In certain cases, the interval between these dates can be as short as a few hours.

Although sample dates are recorded in operational systems, physical labels may be manually modified, potentially introducing discrepancies between the information maintained in the system and the dates displayed on the actual samples.

This solution introduces an additional image-based validation mechanism to help identify such discrepancies and reduce the risk of samples being overlooked.

## Business Problem

Consider a laboratory sample with:

- A predefined maturity date and time.
- A predefined expiry date and time.
- A limited window within which the sample must be tested.

If the physical label is manually modified, the displayed date may no longer correspond to the information originally recorded in the system.

Existing validation mechanisms may not always identify these discrepancies. If a sample is consequently overlooked, it may pass its permitted testing window and become unusable.

## Proposed Solution

The solution leverages a pre-trained vision model to analyse photographs of laboratory sample labels and extract relevant date information.

The workflow is designed as a **secondary validation and fallback mechanism**, complementing existing laboratory checks rather than replacing them.

### Processing Workflow

1. **Image Capture:** Photographs of laboratory sample labels are captured periodically, approximately every 12 hours.
2. **Image Upload:** The captured images are uploaded for processing.
3. **AI-Based Image Processing:** A pre-trained vision model analyses the uploaded images to identify and extract date information from the sample labels.
4. **Date Validation:** The extracted information is evaluated against the relevant sample maturity and expiry dates.
5. **Automated Monitoring:** The solution monitors the sample's permitted testing window.
6. **Alert Generation:** Once the maturity date and time are reached, hourly alerts are triggered to help ensure the sample is tested before expiry.

## High-Level Architecture

```text
Laboratory Sample
       |
       v
Periodic Image Capture
(Every 12 Hours)
       |
       v
Image Upload
       |
       v
Pre-trained Vision Model
       |
       v
Date Information Extraction
       |
       v
Maturity / Expiry Validation
       |
       v
Automated Monitoring
       |
       v
Hourly Alerts
```

## Key Capabilities

- AI-assisted extraction of date information from sample-label photographs.
- Image-based secondary validation of physical sample labels.
- Monitoring of maturity and expiry date windows.
- Automated hourly alerts after the maturity date is reached.
- Additional protection against missed testing windows and potential sample wastage.

## Business Benefits

- Introduces an additional validation layer into existing laboratory workflows.
- Helps identify potential discrepancies between physical labels and system records.
- Supports timely sample testing within the permitted maturity-to-expiry window.
- Reduces the risk of samples being overlooked due to date-related discrepancies.
- Demonstrates the practical application of pre-trained vision models to a real-world operational problem.

## Technology

- Python
- Pre-trained Vision Model
- Image Processing
- Date Information Extraction
- Automated Monitoring and Alerting

*The specific model and supporting technologies can be documented here based on the public demonstration implementation.*

## Scope and Limitations

- This project demonstrates a secondary validation mechanism, not a replacement for existing laboratory systems or validation processes.
- Image capture is periodic rather than continuous.
- Date extraction depends on image quality, label readability and the vision model's interpretation.
- Extracted dates should be validated before being used for operational decisions.
- The public repository uses demonstration code and synthetic sample data; it does not contain proprietary laboratory information or internal company implementation details.

## Disclaimer

This repository is intended for educational and demonstration purposes. It illustrates how pre-trained vision models can be applied to laboratory workflows to provide additional validation and reduce operational risks.

It is not intended to replace established laboratory quality-control procedures or validated laboratory information management systems.
