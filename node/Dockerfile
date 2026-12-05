# Node variant, generic web app.
# Pick this folder when the spec fits JavaScript or TypeScript, or when speed matters most.

# A small, current, long term support image keeps the build fast and the attack surface low.
FROM node:22-alpine

# All app files live in one predictable place inside the container.
WORKDIR /app

# Copy the package files first, on their own.
# Docker caches this layer, so dependency installs only rerun when the package files change.
COPY package*.json ./

# Install the dependencies named in package.json.
# The lock file pins them once it exists, so dependency installs stay stable across builds.
RUN npm install

# Now copy the app source.
COPY . .

# The port the app listens on. The compose file maps this same port to the host.
EXPOSE 3000

# One start command, the same one a judge will trigger through docker compose up.
CMD ["npm", "start"]
