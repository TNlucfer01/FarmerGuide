# Plant Disease Prediction Module

## External Project
This module is powered by the existing project:
🔗 **https://github.com/TNlucfer01/plant-disease**

## Integration Plan
The above GitHub project provides a **trained CNN/MobileViT model** for leaf disease classification. Here is how it connects to this app:

1. **Input:** The farmer uploads a photo of the affected leaf through the app
2. **API Call:** The app sends the image to a hosted inference endpoint (the GitHub project deployed as a REST API, e.g., via Hugging Face Spaces or a cloud VM)
3. **Output:** The API returns:
   - Disease name (e.g., "Tomato Late Blight")
   - Confidence score (%)
   - Recommended treatment
4. The result is passed to → [[crop management guides]] along with severity level

## Hosting the Model (Deployment Plan)
- Deploy the model from the GitHub project as a **FastAPI** or **Flask** REST API
- Host on **Hugging Face Spaces** (free) or **Google Cloud Run** (scalable)
- App sends a `POST /predict` request with the image and receives a JSON response

## Offline Behavior
- If no internet is available, inform the user that disease detection requires connectivity and suggest they take the photo and submit when online