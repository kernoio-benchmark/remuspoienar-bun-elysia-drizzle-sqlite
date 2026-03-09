# Multi-stage Dockerfile for Bun + Elysia + Drizzle + SQLite application

# Build stage
FROM oven/bun:1-alpine AS builder

WORKDIR /app

# Copy package files
COPY package.json bun.lockb* ./

# Install dependencies
RUN bun install --frozen-lockfile

# Copy source code and configuration
COPY . .

# Build the application
RUN bun run bundle

# Production stage
FROM oven/bun:1-alpine AS production

WORKDIR /app

# Copy package files
COPY package.json bun.lockb* ./

# Install production dependencies only
RUN bun install --production --frozen-lockfile

# Copy built application from builder
COPY --from=builder /app/dist ./dist

# Copy database configuration and schema for migrations
COPY drizzle.config.ts ./
COPY src/db/schema.ts ./src/db/schema.ts

# Create SQLite directory with proper permissions
RUN mkdir -p /app/sqlite && \
    chown -R bun:bun /app/sqlite

# Set environment to production
ENV NODE_ENV=production
ENV DB=/app/sqlite/realworld.sqlite

# Expose port (Elysia default)
EXPOSE 3000

# Switch to non-root user
USER bun

# Run migrations and start the application
CMD ["sh", "-c", "bun run migration:run && bun run start"]
