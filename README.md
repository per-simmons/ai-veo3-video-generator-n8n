# AI Video Generator with Google Veo3

## Overview
This is an n8n automation built for a gaming YouTube client. I've stripped away the specific channel details but preserved the core automation process that generates AI videos and distributes them across social media platforms.

## What It Does
- **AI Concept Generation**: Uses GPT-4.1 to create viral video ideas based on gaming topics
- **Script Creation**: Generates captions with trending hashtags and engaging descriptions
- **Video Production**: Creates hyper-realistic videos using Google Veo3 AI model
- **Multi-Platform Distribution**: Automatically posts to 9 social platforms simultaneously
- **Content Management**: Stores video concepts and results in Google Sheets for tracking

## Workflow Process
1. **Daily Trigger**: Automatically runs script generator on schedule
2. **AI Brainstorming**: Generates creative video concepts with viral potential
3. **Prompt Engineering**: Converts ideas into Veo3-compatible cinematic prompts
4. **Video Generation**: Calls Google Veo3 API to create realistic video content
5. **Content Distribution**: Uploads and posts to Instagram, YouTube, TikTok, Facebook, Twitter, LinkedIn, Threads, BlueSky, and Pinterest

## Technical Stack
- **Automation**: n8n workflow engine
- **AI Models**: GPT-4.1 for ideation, Google Veo3 for video generation
- **Distribution**: Blotato API for multi-platform posting
- **Storage**: Google Sheets for content tracking
- **APIs**: FAL.ai for Veo3 access

## Key Features
- Fully automated daily video production
- Multi-platform simultaneous posting
- AI-generated viral content concepts
- Cinematic video quality with Veo3
- Content tracking and analytics integration