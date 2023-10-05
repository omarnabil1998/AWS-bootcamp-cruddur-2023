FROM node:16.18

ENV PORT=3000

WORKDIR /frontend-react-js
COPY package.json ./

RUN npm install
COPY . .

EXPOSE ${PORT}

RUN chown -R node:node /frontend-react-js/node_modules

CMD ["npm", "start"]