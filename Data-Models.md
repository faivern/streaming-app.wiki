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

# 📂 List

id: number
title: string
movies: Movie[]
publicUrl: string
createdAt: string
userId: number

# 👤 User

id: number
email: string
passwordHash: string
displayName: string
createdAt: string

---

## 9. Changelog.md
```markdown
# Changelog

## v0.1.0
- Initialized GitHub repo
- Backend API connected to TMDB
- Created basic MovieList component in React

## v0.2.0 (upcoming)
- Add user list support
- Create/share personal lists

