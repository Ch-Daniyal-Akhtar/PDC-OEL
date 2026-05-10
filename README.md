# Danial Solr PDC Project

A Solr-backed product search app with faceted filtering, autocomplete, highlighting, sorting, and pagination. The frontend is built with Next.js and the search index is powered by Apache SolrCloud.

## What's Included

- `search-app` - Next.js frontend
- `solr-data/schema.json` - schema fields for Solr
- `solr-data/products.csv` - product catalog data

## Requirements

- Java 11 or newer
- Apache Solr 9.8.1 binary release
- Node.js 18+ and npm

## Running the Project

### 1. Extract Solr

Download the Solr binary release and extract it.

### 2. Start SolrCloud

From the Solr folder, run:

```cmd
bin\solr.cmd start -e cloud -noprompt
```

### 3. Create the Collection

```cmd
bin\solr.cmd create -c products
```

### 4. Load the Schema

From the project root, run:

```cmd
curl.exe -X POST -H "Content-Type: application/json" "http://localhost:8983/solr/products/schema" --data-binary "@solr-data\schema.json"
```

### 5. Import the Product Data

```cmd
curl.exe -X POST -H "Content-Type: text/csv" "http://localhost:8983/solr/products/update/csv?commit=true" --data-binary "@solr-data\products.csv"
```

### 6. Start the Frontend

```cmd
cd search-app
npm install
npm run dev
```

Open the app in your browser at:

```cmd
http://localhost:3000
```

## Updating Data

If you change `solr-data/products.csv`, run the CSV import command again to refresh the Solr index.

## Stopping Everything

Stop Solr with:

```cmd
bin\solr.cmd stop -all
```

Then stop the frontend with `Ctrl+C`.

## Features

- Full-text product search
- Search suggestions
- Category and brand filters
- Price filtering
- In-stock toggle
- Sort controls
- Pagination
- Highlighted matches
- Red, green, orange, and white UI theme

## Tech Stack

- Apache SolrCloud
- Next.js
- React
- TypeScript
- Vanilla CSS
