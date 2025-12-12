# Use the official Node.js base image
FROM node:24-alpine

# Set the working directory
WORKDIR /quiz

# Copy package.json and package-lock.json files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose the port your app runs on
EXPOSE 5173

# Start the React app
CMD ["npm", "run", "dev"]
