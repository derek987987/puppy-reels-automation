# 🎬 Automated Instagram Reel Generator (Puppy Edition)

An automated n8n workflow that uses AI to generate and publish viral puppy-themed Instagram Reels daily.

## 📖 Overview

This workflow automates the entire content creation lifecycle: from brainstorming viral ideas and generating high-quality video content to hosting and publishing directly to Instagram.

### How It Works

1.  **Trigger:** The workflow runs automatically every day at 9:00 AM.
2.  **Configuration:** Defines the initial topic (e.g., "random cute puppies") and technical specs (9:16 aspect ratio, 1080p resolution).
3.  **AI Brainstorming (Gemini):**
    *   Gemini acts as a "Viral Content Creator" to generate a unique video idea.
    *   Produces a detailed visual prompt for video generation.
    *   Creates an engaging caption and selects 5 relevant hashtags.
4.  **Video Generation (Google Veo):**
    *   Uses the refined prompt to generate a preview-quality video using Google's Veo model.
5.  **Cloud Hosting (Dropbox):**
    *   The generated video is uploaded to Dropbox.
    *   A public, direct-download link is generated to allow Instagram's API to access the file.
6.  **Publication (Instagram):**
    *   The video is posted as an Instagram Reel with the AI-generated caption and hashtags.
7.  **Cleanup:** The temporary video file is deleted from Dropbox to save space.

---

## ⚙️ Setup Requirements

### 1. n8n Credentials
You will need to configure the following credentials in your n8n instance:
*   **Google Gemini (PaLM) API:** For prompt and video generation.
*   **Dropbox OAuth2:** For hosting the video files temporarily.
*   **Instagram API:** Specifically the Instagram Graph API with permissions to publish content.

### 2. Node Configuration
*   **Workflow Configuration:** You can modify the `videoTopic` value to change the theme of your reels (e.g., from puppies to tech tips).
*   **Schedule Reel Posting:** Adjust the trigger time to suit your audience's peak activity.

---

## 🛠 Tech Stack

*   **[n8n](https://n8n.io/):** Workflow automation and orchestration.
*   **[Google Gemini](https://ai.google.dev/):** LLM for content strategy and prompt engineering.
*   **[Google Veo](https://deepmind.google/technologies/veo/):** AI model for video generation.
*   **[Dropbox API](https://www.dropbox.com/developers):** Temporary storage for media assets.
*   **[Instagram Graph API](https://developers.facebook.com/docs/instagram-platform):** Final content delivery.

---

## ⚠️ Important Notes

*   **API Quotas:** Be mindful of Google Gemini and Instagram API rate limits.
*   **Video Generation Time:** Generating a video with Veo can take 2-5 minutes. Ensure your n8n timeout settings allow for this.
*   **Dropbox Links:** The workflow includes logic to convert standard Dropbox sharing links into direct download links (replacing `www.dropbox.com` with `dl.dropboxusercontent.com`).
