# WebARAM Classeur 2 Ap me mokhir 78 Tours Scraper

This project extracts structured metadata from the WebARAM collection:

https://webaram.com/en/thematique-musique/classeur-2-ap-me-mokhir-78-tours

It is part of **Open Data Armenia**, an initiative focused on collecting, cleaning, and publishing structured datasets related to Armenian cultural heritage worldwide.

## About the collection

This dataset is based on the WebARAM music collection **Classeur 2 Ap me mokhir 78 Tours**.

The collection contains historical Armenian sound recordings presented through item pages with metadata and audio playback.  
Each item may include bibliographic, musical, and archival information such as title, translated title, year, format, vinyl side, editor, musical styles, musicians, instruments, duration, and audio link.

## Output

The scraper generates structured datasets in:

- CSV
- JSONL

## Fields

title  
item_url  
description  
translated_title  
year  
format  
face  
editor  
styles  
musicians  
instruments  
duration  
audio_url  

## Data approach

The dataset is intentionally cleaned in order to keep only meaningful metadata.

Removed from the final export:
- repeated navigation text
- interface elements
- decorative website content
- non-metadata page noise
- internal/redundant fields not useful for structured analysis

## Usage

Install dependencies:

pip install -r requirements.txt

Run scraper:

python main.py

Generate repository documents:

python documents.py

## Open Data Armenia

**Open Data Armenia** is an open heritage data initiative focused on identifying, collecting, structuring, and publishing datasets related to Armenian culture, archives, libraries, museums, music, and historical heritage materials across the world.

The goal is to improve accessibility, reuse, and research potential of Armenian heritage data.

## Rights

This repository contains **metadata only**.

All copyrights belong to their respective owners and source institutions.

This repository does not claim ownership of any original audio, recordings, images, texts, or collection materials hosted by the source website.
