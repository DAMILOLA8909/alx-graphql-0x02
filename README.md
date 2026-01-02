# alx-graphql-0x02

# ALX Rick and Morty App

A Next.js application using GraphQL to fetch Rick and Morty data.

## Features
- Next.js 14 with App Router
- TypeScript
- Tailwind CSS v4
- Apollo Client for GraphQL
- Integration with Rick and Morty GraphQL API

## Setup

1. Clone the repository

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
    ```
    bash
    npm run dev
    ```

4. Open http://localhost:3000

## Project Structure

- `/app` - Next.js App Router pages and layouts

- `/graphql` - Apollo Client setup and queries

- `/components` - Reusable React components

```text
alx-rick-and-morty-app/
├── 📁 pages/                          # Next.js Pages Router
│   ├── _app.tsx                      # App wrapper with ApolloProvider
│   └── index.tsx                     # Homepage with episodes list & pagination
│
├── 📁 components/                     # React components
│   └── 📁 common/                     # Shared components
│       └── EpisodeCard.tsx           # Episode card display component
│
├── 📁 graphql/                        # GraphQL configuration
│   ├── apolloClient.ts               # Apollo Client setup
│   └── queries.ts                    # GraphQL query definitions
│
├── 📁 interfaces/                     # TypeScript interfaces
│   └── index.ts                      # Type definitions (EpisodeProps, etc.)
│
├── 📁 styles/                         # Global styles
│   └── globals.css                   # Global CSS with Tailwind directives
│
├── 📁 public/                         # Static assets
│   ├── favicon.ico
│   └── ... (other static files)
│
├── 📁 .next/                          # Next.js build output (generated)
│
├── 📁 node_modules/                   # Dependencies (generated)
│
├── 📄 package.json                    # Project dependencies and scripts
├── 📄 package-lock.json               # Lock file for dependencies
├── 📄 tsconfig.json                   # TypeScript configuration
├── 📄 next.config.js                  # Next.js configuration
├── 📄 tailwind.config.ts              # Tailwind CSS configuration
├── 📄 postcss.config.js               # PostCSS configuration
├── 📄 .gitignore                      # Git ignore rules
└── 📄 README.md                       # Project documentation
```


## Technologies Used

- Next.js 14

- React 19

- TypeScript

- Tailwind CSS v4

- Apollo Client

- GraphQL

