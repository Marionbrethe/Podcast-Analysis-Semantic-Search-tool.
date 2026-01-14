# Podcast Analysis and Semantic Search tool (WIP) 

This project fetches transcripts from YouTube playlists, analyzes them for themes using an LLM, and enables semantic search over the content.

A Python pipeline that turns a YouTube Podcast playlist into a queryable database. It automatically fetches transcripts, generates episode summaries/themes using GPT-4o, and builds a semantic search index to find specific topics discussed across hours of audio.

The system operates in three main stages:  
Ingestion: Scrapes video URLs from a YouTube playlist and downloads their transcripts (handling auto-generated or manual captions).  

Enrichment: Uses an LLM (gpt-4o-mini) to process the raw text, extracting Key Themes and writing a concise Summary for each episode.  

Indexing & Search:  
Chunks the transcripts into smaller segments.  
Generates vector embeddings for each chunk.  
Allows you to search the podcast history using natural language (e.g., "How do they discuss resilience in parenting?").  

Substack reflections (WIP) 
