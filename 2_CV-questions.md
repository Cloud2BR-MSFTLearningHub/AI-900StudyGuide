# Computer Vision: Sample Questions and Answers

> **Historical study material:** Microsoft retired AI-900 on June 30, 2026. Questions and answers on this page may also describe retired services or outdated product behavior. See the [official AI-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-900) and [current AI-901 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901); their objectives differ.

> Describe features of computer vision workloads on Azure

> **Service lifecycle:** LUIS and Anomaly Detector are retired. Custom Vision is planned to retire September 25, 2028; see [Microsoft's guidance](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview).

> **Note**
>
> The questions and answers provided in this study guide are for practice purposes only and are not official practice questions. They are retained for historical learning; AI-900 is no longer an active exam. For additional preparation materials and the most up-to-date information, please refer to the [official Microsoft documentation](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-fundamentals/?practice-assessment-type=certification).

<details markdown="1">
<summary><b>List of References</b> (Click to expand)</summary>

- [Custom Vision documentation - Quickstarts, Tutorials, API Reference](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/)
- [What is Custom Vision? - Azure AI services](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview)
- [Azure AI Custom Vision | Microsoft Azure](https://azure.microsoft.com/en-us/products/ai-services/ai-custom-vision)

</details>

<details markdown="1">
<summary><b>List of questions/answers </b> (Click to expand)</summary>

- [Q1: Identifying AI Services for Sentiment Analysis](#q1-identifying-ai-services-for-sentiment-analysis)
- [Q2: Extracting Key Phrases from Text](#q2-extracting-key-phrases-from-text)
- [Q3: Translating Text Between Languages](#q3-translating-text-between-languages)
- [Q4: Detecting Language of Text](#q4-detecting-language-of-text)
- [Q5: Identifying Objects in Images](#q5-identifying-objects-in-images)
- [Q6: Extracting Text from Images](#q6-extracting-text-from-images)
- [Q7: Analyzing Speech for Keywords](#q7-analyzing-speech-for-keywords)
- [Q8: Detecting Anomalies in Data](#q8-detecting-anomalies-in-data)
- [Q9: Building Conversational Agents](#q9-building-conversational-agents)
- [Q10: Translating Speech in Real-Time](#q10-translating-speech-in-real-time)
- [Q11: Choosing the Right Azure Cognitive Service](#q11-choosing-the-right-azure-cognitive-service)
- [Q12: Identifying AI Services for Document Processing](#q12-identifying-ai-services-for-document-processing)
- [Q13: Extracting Data from Business Cards](#q13-extracting-data-from-business-cards)
- [Q14: Extracting Data from Medical Forms](#q14-extracting-data-from-medical-forms)
- [Q15: Extracting Information from Scanned Documents](#q15-extracting-information-from-scanned-documents)
- [Q16: Analyzing Images for Specific Criteria](#q16-analyzing-images-for-specific-criteria)
- [Q17: Identifying Computer Vision Tasks](#q17-identifying-computer-vision-tasks)

</details>

> **Tip**
>
> **Azure Computer Vision Services Overview:**

| Service | Primary Purpose | Key Capabilities | Use Cases |
|---------|-----------------|------------------|-----------|
| **Computer Vision** | Pre-built image analysis | Object detection, OCR, image description | Content moderation, accessibility |
| **Custom Vision** | Custom image classification | Train custom models, object detection | Brand recognition, quality control |
| **Face API** | Face detection and recognition | Face detection, verification, identification | Security systems, photo organization |
| **Form Recognizer** | Document data extraction | OCR, key-value pairs, table extraction | Invoice processing, form automation |

> **Tip**
>
> **Computer Vision Capabilities:**

| Capability | Description | Output Example |
|------------|-------------|----------------|
| **Image Analysis** | Analyze visual content | Tags, categories, descriptions |
| **Object Detection** | Locate and identify objects | Bounding boxes with labels |
| **OCR (Read API)** | Extract text from images | Structured text data |
| **Spatial Analysis** | Analyze people and spaces | People counting, social distancing |
| **Image Classification** | Categorize entire images | Single category per image |
| **Face Detection** | Find faces in images | Face coordinates and attributes |

> **Tip**
>
> **Custom Vision Training Process:**

| Step | Description | Key Considerations |
|------|-------------|-------------------|
| **1. Create Project** | Set up classification or detection project | Choose domain (General, Food, etc.) |
| **2. Upload Images** | Provide training images | Minimums depend on project type; see [quotas](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/limits-and-quotas). |
| **3. Tag Images** | Label objects or classify images | Consistent and accurate tagging |
| **4. Train Model** | Build custom model | Multiple iterations for improvement |
| **5. Evaluate Performance** | Review precision and recall | Threshold adjustment |
| **6. Publish Model** | Deploy for prediction | API endpoint creation |

> **Tip**
>
> **OCR and Text Extraction:**

Select an OCR or Document Intelligence model based on the input, required structure, supported formats, language, and API version. See [Document Intelligence limits](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/service-limits).

> **Tip**
>
> **Image Classification vs Object Detection:**

| Aspect | Image Classification | Object Detection |
|--------|---------------------|------------------|
| **Purpose** | Categorize entire image | Find and locate specific objects |
| **Output** | One or multiple labels per image | Multiple bounding boxes with labels |
| **Training Data** | Images with one or more labels | Images with object annotations |
| **Use Cases** | Content filtering, photo organization | Security monitoring, inventory tracking |
| **Azure Service** | Custom Vision (Classification) | Custom Vision (Object Detection) |

> **Tip**
>
> **Computer Vision Tasks and Techniques:**

| Task | Description | Technical Approach |
|------|-------------|-------------------|
| **Image Classification** | Assign category to entire image | Convolutional Neural Networks |
| **Object Detection** | Locate objects with bounding boxes | YOLO, R-CNN algorithms |
| **Semantic Segmentation** | Label each pixel | Pixel-level classification |
| **Instance Segmentation** | Separate individual objects | Object boundaries and classes |
| **Face Recognition** | Identify specific individuals | Feature extraction and matching |
| **Optical Character Recognition** | Convert images to text | Text detection and recognition |

> **Tip**
>
> **Azure Form Recognizer Models:**

| Model Type | Purpose | Key Features |
|------------|---------|--------------|
| **Prebuilt Invoice** | Process invoices | Extract vendor, amount, date |
| **Prebuilt Receipt** | Process receipts | Extract merchant, total, items |
| **Prebuilt Business Card (legacy)** | Process business cards | Deprecated in Document Intelligence v4.0; see [model guidance](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/business-card). |
| **Prebuilt ID Document** | Process ID cards/passports | Extract personal information |
| **Custom Model** | Domain-specific forms | Train on your specific documents |
| **Layout Model** | Extract structure | Tables, text, selection marks |

> **Tip**
>
> **Face API Capabilities:**

| Operation | Purpose | Use Case |
|-----------|---------|----------|
| **Detect** | Find faces in images | Detect face locations; supported attributes vary |
| **Verify** | Compare two faces | Identity verification |
| **Identify** | Match face to person | Access control, photo tagging |
| **Group** | Cluster similar faces | Photo organization |
| **Find Similar** | Find matching faces | Duplicate detection |

> **Tip**
>
> **Computer Vision Performance Metrics:**

| Metric | Description | When to Use |
|--------|-------------|-------------|
| **Precision** | Correct positive predictions / Total positive predictions | When false positives are costly |
| **Recall** | Correct positive predictions / Total actual positives | When false negatives are costly |
| **F1-Score** | Harmonic mean of precision and recall | Balanced performance measure |
| **Accuracy** | Correct predictions / Total predictions | Overall performance |
| **mAP** | Mean Average Precision | Object detection evaluation |
| **IoU** | Intersection over Union | Object localization accuracy |

> **Tip**
>
> **Image Preprocessing Best Practices:**

| Technique | Purpose | Implementation |
|-----------|---------|----------------|
| **Normalization** | Standardize pixel values | Scale to 0-1 range |
| **Resizing** | Consistent input dimensions | Maintain aspect ratio |
| **Data Augmentation** | Increase training variety | Rotation, flipping, cropping |
| **Noise Reduction** | Improve image quality | Gaussian blur, median filter |
| **Contrast Enhancement** | Improve visibility | Histogram equalization |

> **Tip**
>
> **Azure Computer Vision Pricing Tiers:**

Limits, availability, and pricing depend on service and tier; do not assume projects are unlimited. See [Custom Vision quotas](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/limits-and-quotas) and current pricing.

> **Tip**
>
> **Common Computer Vision Challenges:**

| Challenge | Description | Solution |
|-----------|-------------|----------|
| **Poor Image Quality** | Blurry, dark, or low-resolution images | Image preprocessing, better lighting |
| **Occlusion** | Objects partially hidden | Multiple viewpoints, data augmentation |
| **Scale Variation** | Objects at different sizes | Multi-scale training data |
| **Lighting Conditions** | Varying illumination | Normalize lighting, diverse training data |
| **Background Clutter** | Busy backgrounds | Focus on object features, segmentation |

> **Tip**
>
> **Real-World Computer Vision Applications:**

| Industry | Application | Azure Service |
|----------|-------------|---------------|
| **Retail** | Product recognition, inventory | Custom Vision |
| **Healthcare** | Medical image analysis | Computer Vision + Custom models |
| **Manufacturing** | Quality control, defect detection | Custom Vision |
| **Security** | Surveillance, access control | Face API, Computer Vision |
| **Automotive** | Autonomous driving, parking | Computer Vision, Custom Vision |
| **Agriculture** | Crop monitoring, pest detection | Custom Vision |

> **Tip**
>
> **API Response Formats:**

| Service | Response Type | Key Fields |
|---------|---------------|------------|
| **Computer Vision** | JSON | categories, tags, description, objects |
| **Custom Vision** | JSON | predictions, probability, boundingBox |
| **Face API** | JSON | faceId, faceRectangle, faceAttributes |
| **Form Recognizer** | JSON | pages, tables, keyValuePairs |

> **Tip**
>
> **Integration Patterns:**

| Pattern | Description | Benefits |
|---------|-------------|----------|
| **REST API** | Direct HTTP calls | Simple integration, language agnostic |
| **SDK Integration** | Use official SDKs | Strongly typed, error handling |
| **Logic Apps** | No-code integration | Visual workflow design |
| **Power Platform** | Citizen developer tools | Business user friendly |
| **Azure Functions** | Serverless processing | Event-driven, scalable |

> **Tip**
>
> **Security and Compliance:**

Protect credentials, use supported identity and network controls, and evaluate data handling and applicable obligations. Product capabilities alone do not establish compliance.

## Q1: Identifying AI Services for Sentiment Analysis

> Which service should you use to analyze customer reviews and determine whether they are positive, negative, or neutral?

**Options:**
- [x] A. Text Analytics `This is the correct answer because Text Analytics is used for analyzing unstructured text data, such as sentiment analysis.`
- [ ] B. Language Understanding `This is incorrect because Language Understanding (LUIS) is used for building natural language understanding models, not for sentiment analysis.`
- [ ] C. Custom Vision `This is incorrect because Custom Vision is used for image classification and object detection, not for analyzing text data.`
- [ ] D. Form Recognizer `This is incorrect because Form Recognizer is used for extracting text and data from forms and documents, not for sentiment analysis.`


## Q2: Extracting Key Phrases from Text

> Which service should you use to extract important phrases and keywords from a large collection of documents?

**Options:**
- [x] A. Text Analytics `This is the correct answer because Text Analytics is used for extracting key phrases and keywords from unstructured text data.`
- [ ] B. Language Understanding `This is incorrect because Language Understanding (LUIS) is used for building natural language understanding models, not for extracting key phrases.`
- [ ] C. Custom Vision `This is incorrect because Custom Vision is used for image classification and object detection, not for analyzing text data.`
- [ ] D. Form Recognizer `This is incorrect because Form Recognizer is used for extracting text and data from forms and documents, not for extracting key phrases.`


## Q3: Translating Text Between Languages

> Which service should you use to translate text from one language to another?

**Options:**
- [ ] A. Text Analytics `This is incorrect because Text Analytics is used for analyzing unstructured text data, not for translating text.`
- [x] B. Translator `This is the correct answer because Translator is used for translating text between different languages.`
- [ ] C. Custom Vision `This is incorrect because Custom Vision is used for image classification and object detection, not for translating text.`
- [ ] D. Form Recognizer `This is incorrect because Form Recognizer is used for extracting text and data from forms and documents, not for translating text.`

## Q4: Detecting Language of Text

> Which service should you use to identify the language of a given text?

**Options:**
- [x] A. Text Analytics `This is the correct answer because Text Analytics includes language detection capabilities.`
- [ ] B. Language Understanding `This is incorrect because Language Understanding (LUIS) is used for building natural language understanding models, not for detecting the language of text.`
- [ ] C. Custom Vision `This is incorrect because Custom Vision is used for image classification and object detection, not for detecting the language of text.`
- [ ] D. Form Recognizer `This is incorrect because Form Recognizer is used for extracting text and data from forms and documents, not for detecting the language of text.`


## Q5: Identifying Objects in Images

> Which service should you use to identify and label objects in images, such as cars, trees, and buildings?

**Options:**
- [ ] A. Text Analytics `This is incorrect because Text Analytics is used for analyzing unstructured text data, not for identifying objects in images.`
- [ ] B. Language Understanding `This is incorrect because Language Understanding (LUIS) is used for building natural language understanding models, not for identifying objects in images.`
- [x] C. Custom Vision `This is the correct answer because Custom Vision allows you to train a custom model to identify and label specific objects in images.`
- [ ] D. Form Recognizer `This is incorrect because Form Recognizer is used for extracting text and data from forms and documents, not for identifying objects in images.`

## Q6: Extracting Text from Images

OCR extracts text from images. Document Intelligence (formerly Form Recognizer) also supports OCR and structured document extraction, so the former single-choice answer incorrectly ruled it out. See [Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview).

## Q7: Analyzing Speech for Keywords

Use Speech-to-Text to transcribe audio, then use an appropriate text-analysis capability to extract key phrases. Transcription by itself does not perform key-phrase extraction.

## Q8: Detecting Anomalies in Data

Anomaly Detector retired October 1, 2026. Microsoft recommends evaluating [Fabric real-time anomaly detection or the open-source project](https://learn.microsoft.com/en-us/previous-versions/azure/ai-services/anomaly-detector/overview).

## Q9: Building Conversational Agents

LUIS retired March 31, 2026. For new conversational solutions evaluate Microsoft Foundry and current service lifecycle guidance; conversational language understanding itself is scheduled to retire March 31, 2029. See [Microsoft's guidance](https://learn.microsoft.com/en-us/azure/ai-services/language-service/conversational-language-understanding/overview).

## Q10: Translating Speech in Real-Time

> Which service should you use to translate spoken language in real-time during a conversation?

**Options:**
- [ ] A. Text Analytics `This is incorrect because Text Analytics is used for analyzing unstructured text data, not for translating spoken language.`
- [x] B. Speech Translation `This is the correct answer because Speech Translation is used for translating spoken language in real-time during conversations.`
- [ ] C. Custom Vision `This is incorrect because Custom Vision is used for image classification and object detection, not for translating spoken language.`
- [ ] D. Form Recognizer `This is incorrect because Form Recognizer is used for extracting text and data from forms and documents, not for translating spoken language.`

## Q11: Choosing the Right Azure Cognitive Service

Custom Vision historically supported custom image models, but is planned to retire September 25, 2028. Microsoft recommends evaluating alternatives such as Azure Machine Learning AutoML for custom classification and detection; see [migration guidance](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview). A custom model does not necessarily mean Custom Vision.

## Q12: Identifying AI Services for Document Processing

> Which service should you use to extract key information such as dates, amounts, and vendor names from scanned invoices?

**Options:**
- [ ] A. Text Analytics `This is incorrect because Text Analytics is used for analyzing unstructured text data, such as sentiment analysis and key phrase extraction.`
- [ ] B. Language Understanding `This is incorrect because Language Understanding (LUIS) is used for building natural language understanding models, not for extracting structured data from scanned documents.`
- [ ] C. Custom Vision `This is incorrect because Custom Vision is used for image classification and object detection, not for extracting structured data from scanned documents.`
- [x] D. Form Recognizer `This is the correct answer because Form Recognizer is designed to extract key information such as dates, amounts, and vendor names from scanned documents like invoices.`

## Q13: Extracting Data from Business Cards

The Document Intelligence business card model was deprecated starting with v4.0; earlier supported API versions differ. Verify the model/version and evaluate a suitable current extraction approach. See [business card guidance](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/business-card).

## Q14: Extracting Data from Medical Forms

Document Intelligence can extract structured data from documents, but accuracy and supported fields depend on the model, document, and version. Validate the specific workflow, protect health information, and assess applicable privacy and compliance obligations.

## Q15: Extracting Information from Scanned Documents

> Which service should you use to analyze and extract structured data, such as text, key/value pairs, and tables, from scanned receipts?

**Options:**
- [ ] A. Text Analytics `This is incorrect because Text Analytics is used for analyzing unstructured text data, such as sentiment analysis and key phrase extraction.`
- [ ] B. Language Understanding `This is incorrect because Language Understanding (LUIS) is used for building natural language understanding models, not for extracting structured data from scanned documents.`
- [ ] C. Custom Vision `This is incorrect because Custom Vision is used for image classification and object detection, not for extracting structured data from scanned documents.`
- [x] D. Form Recognizer `This is the correct answer because Form Recognizer is designed to extract text, key/value pairs, and table data from scanned documents, such as receipts and invoices.`


## Q16: Analyzing Images for Specific Criteria

Image captions alone do not guarantee detection of every tree or a visible horizon. Evaluate a suitable detection or classification approach against labeled examples, define confidence thresholds, and include appropriate review.

## Q17: Identifying Computer Vision Tasks

> Identifying and labeling each pixel in an image to determine whether it belongs to a car, road, or pedestrian is an example of:

**Options:**
- [ ] A. Image classification `This is incorrect because image classification involves categorizing the entire image into a single category, not labeling individual pixels.`
- [ ] B. Object detection `This is incorrect because object detection involves identifying and locating objects within an image, often using bounding boxes, not labeling individual pixels.`
- [ ] C. Optical character recognition (OCR) `This is incorrect because OCR involves recognizing and extracting text from images, not labeling individual pixels.`
- [x] D. Semantic segmentation `This is the correct answer because semantic segmentation involves classifying each pixel in an image into a category, such as car, road, or pedestrian.`
