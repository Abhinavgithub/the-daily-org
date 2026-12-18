---
title: Generating PDFs from Apex with Blob.toPdf() in Spring '26
original_title: Generate PDFs from Apex with Blob.toPdf() in Spring '26
url: https://dev.to/juanma_garrido_1974/generate-pdfs-from-apex-with-blobtopdf-in-spring-26-1jbb
source: dev.to
source_type: community
date: 2026-12-18
section: apex-and-platform
personas:
  - developer
  - architect
tags:
  - blob-topdf
  - apex
  - visualforce
  - pdf-generation
  - spring-26
authors:
  - Juan Manuel Garrido
why_read: You will learn that Blob.toPdf() now shares Visualforce's rendering engine, so PDFs can be built from HTML in Apex without a Visualforce page. You will also see what to test before migrating existing documents.
interest_score: 6
depth_score: 4
novelty_score: 5
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Visualforce and Blob.toPdf() both use the same rendering engine
  left:
    heading: Visualforce
    points:
      - Needs a Visualforce page
      - Template is declarative
      - Entry point PageReference.getContentAsPDF()
  right:
    heading: Blob.toPdf()
    points:
      - No Visualforce page needed
      - HTML generated from Apex
      - Entry point Blob.toPdf()
  icons:
    - doc
    - code
held_from: 2026-12-15
---

The author notes that Blob.toPdf() already existed, but in Spring '26 it uses the same rendering engine as Visualforce. The practical gains are better support for fonts and international characters, and more consistent output across generated documents. Developers can now build a PDF from HTML directly in Apex, without a Visualforce page.

The article sets the two paths side by side. A Visualforce page uses renderAs="pdf" and needs a page, while Blob.toPdf() takes an HTML string generated in Apex. A short example shows the same heading produced by each route.

The author advises that Visualforce remains valid and the engine still has limitations, so existing PDFs need not be rewritten at once. For new work, check what the platform offers before building another Visualforce page, and test existing documents in a sandbox first, since a rendering change can alter their appearance. The document types most worth reviewing include invoices, delivery notes, purchase orders, quotes, receipts and accounting reports.
