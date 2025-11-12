# Use the official NGINX base image
FROM nginx:latest

# Copy our custom index.html to the NGINX web root
COPY index.html /usr/share/nginx/html/index.html

# Expose the default NGINX port
EXPOSE 80

# Start NGINX in the foreground (default CMD from base image)
CMD ["nginx", "-g", "daemon off;"]