# -----------------------------
# Node.js 20 LTS for Dev
# -----------------------------
FROM node:20-alpine

# Set working directory
WORKDIR /usr/src/app

# Install dependencies
# Use npm install instead of ci for dev flexibility
COPY package.json package-lock.json* ./
RUN npm install --legacy-peer-deps

# Copy all source files
COPY . .

# Expose Next.js dev port
EXPOSE 3000

# Start Next.js in development mode (hot reload)
CMD ["npm", "run", "dev"]