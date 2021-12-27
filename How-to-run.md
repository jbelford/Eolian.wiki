# Requirements
* Node 14 LTS
* Mongo
* YouTube API key
* Bing API key
* Spotify API key
* Discord token
* SoundCloud Api key (Recommended but optional)

# Steps

1. Clone this project
2. `npm install`
3. Set environment variables.
    * See `src\common\env.ts` for the full list of environment variables
    * This project uses DotEnv so you can add them to a `.env` file in the project root
4. `npm run build`
5. `npm start` 

# Troubleshooting

## How to get SoundCloud key?
You will need a client id and secret. However, SoundCloud does not accept new API application. You can use placeholder values for these environment variables and the bot will still work. However, anytime the bot tries to do something with SoundCloud it will fail. 

# Docker Alternative

Docker may be a faster way to get up and running and will avoid installation issues.

Simply build the image and run the container. You will still need to pass the required environment variables when running the container.

Example building docker image and running the container in the background:
```sh
docker build . -t eolian:latest
docker run --env-file ./.env -d -p 80:80 eolian:latest
```

