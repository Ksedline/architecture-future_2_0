FROM node:18-alpine

WORKDIR /app

COPY package.json /app/
ENV HUSKY=0
RUN npm install --ignore-scripts

COPY ./app/config.json /app/config.json
COPY ./app/radar.json /app/radar.json
COPY ./radar /app/radar
COPY ./public /app/public

EXPOSE 3000:3000

RUN npm run build
CMD ["npm", "run", "serve"]
