FROM node:22-alpine

WORKDIR /app

# Copy package files first for faster Docker layer caching
COPY package*.json ./
RUN npm install

# Copy the rest of the Docusaurus application code
COPY . .

EXPOSE 3000

CMD ["npm", "run", "start", "--", "--host", "0.0.0.0"]
