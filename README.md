# scrybe:  for **Real-Time Meeting Transcription**


scrybeai for **real-time meeting transcription** using **meeting bots** and direct **streaming from web/mobile apps**. It extracts knowledge from various platforms including:

- **Google Meet**


It focuses on doing one job well: **clean, private, real-time transcription under your control so you can safely build on top**.



<p align="center">
  <img src="assets/simplified_flow.png" alt="scrybe Architecture Flow" width="100%"/>
</p>


- [api-gateway](./services/api-gateway): Routes API requests to appropriate services
- [bot-manager](./services/bot-manager): Handles bot lifecycle management
- [scrybe-bot](./services/scrybe-bot): The bot that joins meetings and captures audio
- [WhisperLive](./services/WhisperLive): Real-time audio transcription service
- [transcription-collector](./services/transcription-collector): Processes and stores transcription segments
- [Database models](./libs/shared-models/shared_models/models.py): Data structures for storing meeting information


### Features:
- **Google Meet Bot Integration**: Programmatically send bots to join and transcribe meetings
- **Real-time multilingual transcription** supporting **99 languages** with **Whisper**
- **Real-time translation** across all 99 supported languages
- **Speaker identification:** Speaker identification 
- **Real-Time Transcription**: Access meeting transcripts as they happen 

=

## Self-Deployment

For **security-minded companies**, scrybe offers complete **self-deployment** options.

To run scrybe locally on your own infrastructure, the primary command you'll use after cloning the repository is `make all`. This command sets up the environment (CPU by default, or GPU if specified), builds all necessary Docker images, and starts the services. 



Detailed instructions: [Local Deployment and Testing Guide](DEPLOYMENT.md).






