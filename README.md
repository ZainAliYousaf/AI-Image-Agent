# AI Image Agent

An AI-powered full-stack application that processes images through natural language commands. It uses Gemini to understand user requests and execute image-processing tasks automatically.

## Features

- Natural language image processing
- Image format conversion
- Image compression to a target file size
- Image-to-PDF conversion
- Multiple image processing
- Individual file downloads
- Input validation and temporary file cleanup

## Tech Stack

- **Frontend:** React, Vite, CSS
- **Backend:** Python, FastAPI
- **AI:** Google Gemini API
- **Image Processing:** Pillow

## How It Works

1. Upload images and enter a natural language command.
2. Gemini interprets the request and generates an action plan.
3. The backend routes the request to the appropriate processing tool.
4. Processed files become available for download.

## Example Commands

- Convert these images to PNG.
- Compress this image to under 100 KB.
- Convert these images into a PDF.

## Setup

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Configure your Gemini API key in the backend environment file.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## License

For educational and learning purposes.
