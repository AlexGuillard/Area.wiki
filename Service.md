# Adding a Service in Your NestJS Application

## Introduction

When adding a new service to your NestJS application, it's essential to follow a structured approach. This guide outlines the necessary steps to create a service, including the creation of a controller, service, module, and any additional components specific to the service.

## Prerequisites

Before you begin, make sure you have the following:

- Node.js installed on your machine.
- A NestJS application set up.

## Step-by-Step Guide

### 1. Create Service Components

Navigate to the `src/services` folder in your NestJS project and create the following components for your new service:

- **Controller:** Handles incoming requests and communicates with the service.
- **Service:** Contains the business logic and interacts with external APIs or databases.
- **DTO (Data Transfer Object):** Captures the data sent by the API of the service.


### 2. Import Service Module

In the `src/services` folder, create a module file (e.g., `your-service.module.ts`) and import your service components.

```typescript
// your-service.module.ts

import { Module } from '@nestjs/common';
import { YourServiceController } from './your-service.controller';
import { YourServiceService } from './your-service.service';

@Module({
  controllers: [YourServiceController],
  providers: [YourServiceService],
})
export class YourServiceModule {}
```

### 3. Add DTO for the Service

Create a DTO to capture the data sent by the API of your service. For example, a GitHub service DTO may look like this:

```typescript
// your-service.dto.ts

import { ApiProperty } from "@nestjs/swagger";

export class YourServiceDto {
  @ApiProperty({ description: 'Replace with your DTO property' })
  propertyName: string;
  // Add more DTO properties using ApiProperty decorators
}
```
### 4. Create a Strategy

In the `src/strategy` folder, create a strategy file (e.g., `your-service.strategy.ts`). This file should contain the strategy for your service, including the client ID and secret.

```typescript
// your-service.strategy.ts

import { ReplaceWithStrategy } from 'replace-with-package'; // Replace with actual import

export class YourServiceStrategy extends ReplaceWithStrategy {
  constructor() {
    super({
    clientID: 'replace-with-your-client-id',
    clientSecret: 'replace-with-your-client-secret',
    // Add any additional strategy options
    });
  }
}
```