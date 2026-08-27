# Cloudflare Worker AI Transcription Simulation

This Cloudflare Worker example simulates an AI transcription pipeline. It demonstrates how a serverless function can receive an audio data payload, simulate processing it with an external AI transcription service, and return the transcribed text. This illustrates the core logic for building a reliable and scalable transcription backend using Cloudflare Workers.

## Language

`javascript`

## How to Run

1. Save the code as `worker.js`.
2. Create a new Cloudflare Worker project (e.g., using `wrangler init` or the Cloudflare dashboard).
3. Replace the default Worker code (e.g., `src/index.js`) with the content of `worker.js`.
4. Deploy your Worker using the `wrangler deploy` CLI command.
5. Send a POST request to your deployed Worker's URL (e.g., `curl -X POST -H "Content-Type: application/json" -d '{"audio_data": "base64_encoded_audio_string"}' YOUR_WORKER_URL/transcribe`).

## Original Article

This example accompanies the Turkish article: [Cloudflare Workers ile Güvenilir Yapay Zeka Transkripsiyon Hattı Nasıl Kurulur?](https://fatihsoysal.com/blog/cloudflare-workers-ile-guvenilir-yapay-zeka-transkripsiyon-hatti-nasil-kurulur/).

## License

MIT — see [LICENSE](LICENSE).
