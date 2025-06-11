# Data Models

## Overview
This page outlines the data structures used across the application, both in frontend TypeScript and backend models.

## 🎬 Movie
```ts
id: number
name: string
releaseDate: string
platforms: string[]
coverImageUrl: string
genres: string[]
description: string
rating: number
```ts
## 📂 List
```ts
id: number
title: string
movies: Movie[]
publicUrl: string
createdAt: string
userId: number
```ts
## 👤 User
```ts
id: number
email: string
passwordHash: string
displayName: string
createdAt: string
```ts
