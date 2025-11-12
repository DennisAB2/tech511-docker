# Base image
FROM node:20

# Label (metadata)
LABEL maintainer="dennisbbh@gmail.com"
LABEL description="Sparta Node.js v20 test app (frontend)"

# Set working directory inside the container
WORKDIR /usr/src/app

# Copy app files into the container
COPY app/ .

RUN npm install

# Expose app port (default: 3000)
EXPOSE 3000

# Start command
CMD ["npm", "start"]