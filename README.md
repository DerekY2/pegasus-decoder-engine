# pegasus-decoder-engine

A video analysis pipeline that ingests videos from cloud data stores. Indexes, embeds, then texts. A visualization of an Encoder-Decoder Transformer architecture.

## About

This application receives videos from blob/object storage (S3, Vultr) and processes them through a multimodal pipeline:

1. **Marengo 3.0** (Embedding Engine)
2. **Pegasus 1.2** (Analysis Engine)

The system evaluates multiple aspects of the injested video including confidence, clarity, speech rate, eye contact, body language, and voice tone.

## Features

- **Cloud Storage Integration** - Ingest videos directly from S3, Vultr, or other object storage via URL
- **Video Indexing** - Semantic video indexing powered by Marengo 3.0 embedding engine
- **AI Analysis** - Comprehensive video analysis using Pegasus 1.2
- **Performance Metrics** - Numerical ratings for multiple categories:
  - Confidence
  - Clarity
  - Speech Rate
  - Eye Contact
  - Body Language
  - Voice Tone
- **Key Points** - Summarizes overall strengths and weaknesses

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Backend** | Python, Flask |
| **AI/ML** | TwelveLabs API |
| **Containerization** | Docker |

## Prerequisites

- Python 3.11+
- A [Twelve Labs](https://twelvelabs.io/) API key
- A Twelve Labs Index ID

## Installation

### Local Development

1. **Clone the repository**
   ```bash
   git clone ...
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   
   Copy the example environment file and fill in your credentials:
   ```bash
   cp .example.env .env
   ```
   
   Then edit `.env` with your Twelve Labs credentials:
   ```env
   API_KEY=your_twelvelabs_api_key
   API_URL=https://api.twelvelabs.io/v1.3
   INDEX_ID=your_twelvelabs_index_id
   ```

5. **Run the application**
   ```bash
   python app.py
   ```

## Usage

1. Send a POST request to `/upload` with a `video_url` pointing to your video in cloud storage (S3, Vultr, etc.)
2. The video is indexed using Marengo 3.0 embedding engine
3. Pegasus 1.2 analyzes the indexed video and scores interview parameters
4. Receive JSON response with performance metrics and key points

### Example Request

```bash
curl -X POST http://localhost:6767/upload \
  -H "Content-Type: application/json" \
  -d '{"video_url": "https://your-storage.com/video.mp4"}'
```

## Docker Deployment

1. **Build the Docker image**
   ```bash
   docker build -t twelvelabs-app .
   ```

2. **Run the container**
   ```bash
   docker run -p 6767:6767 --env-file .env app
   ```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Serves the main interview interface |
| `POST` | `/upload` | Indexes and analyzes a video from cloud storage (accepts `video_url` in JSON body) |

## Project Structure

```
root/
├── app.py
├── Dockerfile
├── README.md
├── requirements.txt
├── .dockerignore
├── .example.env
└── .gitignore
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `API_KEY` | Your Twelve Labs API key | Yes |
| `API_URL` | Twelve Labs API base URL | Yes |
| `INDEX_ID` | Your Twelve Labs index ID | Yes |


