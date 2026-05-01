FROM node:18-alpine

WORKDIR /app

COPY package.json ./
COPY apps/backend/package.json apps/backend/
COPY packages/db/package.json packages/db/

# We'll assume a local npm install logic for monorepo
RUN npm install

COPY . .

WORKDIR /app/packages/db
RUN npx prisma generate

WORKDIR /app/apps/backend
RUN npm run build

EXPOSE 4000
CMD ["npm", "start"]
