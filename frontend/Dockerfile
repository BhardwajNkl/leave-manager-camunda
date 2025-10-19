# Stage 1: Build Angular App
FROM node:22-bullseye AS build

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy full source code
COPY . .

# Build Angular app for production
RUN npm run build -- --configuration production

# Stage 2: Serve App with NGINX
FROM nginx:latest

# Copy build output to NGINX html directory
COPY --from=build /app/dist/leave-manager-frontend/ /usr/share/nginx/html/

# Create NGINX config to handle any route through the angular app only.
RUN echo 'server { \
    listen 80; \
    server_name localhost; \
    root /usr/share/nginx/html; \
    index index.html; \
    location / { \
        try_files $uri $uri/ /index.html; \
    } \
}' > /etc/nginx/conf.d/default.conf

# Expose default HTTP port
EXPOSE 80

# Start server
CMD ["nginx", "-g", "daemon off;"]
