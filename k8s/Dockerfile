# Use Node.js official image (Alpine for smaller size)
FROM node:22-alpine

# Install build tools for native modules
RUN apk add --no-cache python3 make g++ bash

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies and rebuild sqlite3 inside container
RUN npm install --build-from-source sqlite3

# Copy the rest of the app
COPY . .

# Expose your app port
EXPOSE 3000

# Start your app
CMD ["npm", "start"]
