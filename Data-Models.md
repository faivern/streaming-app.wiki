# Data Models

## Movie
```ts
id: number
name: string
releaseDate: string
platforms: string[]

# List

id: number
title: string
movies: Movie[]
publicUrl: string

# User

id: number
email: string
passwordHash: string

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