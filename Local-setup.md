# Prerequisites
- NodeJS
- Typescript
- npm or pnpm (pnpm preferred for local development)

# Setup
1. Clone the project: `git clone https://github.com/bnlabs/mello.git`
2. Change directory into the project: `cd mello`
3. Create `.env` file in the root directory of the project: `mkdir .env`
4. Go to [LiveKit Cloud](https://cloud.livekit.io/) and set up a LiveKit project
5. Setup environment variables in the `.env file`, the following are needed in `.env` file:
 - `LIVEKIT_API_KEY`
 - `LIVEKIT_API_SECRET`
 - `LIVEKIT_WS_URL`

6. Install dependencies: `pnpm run i`
7. Run the project: `pnpm run dev`
