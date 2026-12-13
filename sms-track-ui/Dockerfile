
# ==========================================
# Stage 1: Build Angular Application
# ==========================================

FROM node:22-alpine AS build

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy Angular source code
COPY . .

# Build Angular application
RUN npm run build


# ==========================================
# Stage 2: Deploy Using Nginx
# ==========================================

FROM nginx:alpine

# Remove default Nginx files
RUN rm -rf /usr/share/nginx/html/*

# Copy Angular production build
COPY --from=build /app/dist/sms-track-ui/browser/ /usr/share/nginx/html/

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
