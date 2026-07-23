FROM node:22-alpine AS builder
ARG REACT_APP_USER_SERVICE
ARG REACT_APP_SEARCH_SERVICE
ARG REACT_APP_BOOKING_SERVICE
ARG REACT_APP_PAYMENT_SERVICE
ARG REACT_APP_NOTIFICATION_SERVICE
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
