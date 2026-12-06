# Faustus University

I'm a high-school math teacher in Raytown, Missouri. With Grok I've been building Faustus University, a hidden preview of a literary “great conversation” site: an interactive star map of who read whom, a Folio page for each work, hosted public-domain readings, and machine-read audiobooks where we make them.

The preview is at [https://faustus-university.pages.dev](https://faustus-university.pages.dev). It is noindex on purpose. The public domain, faustus.university, is not live yet. This profile describes the project; the site source is not in a public repository.

## What's built

Counts below were taken from the project's catalog files on 6 December 2026.

- **Catalog.** The current star-map catalog has 885 works.
- **Hosted readings.** The preview hosts 1,520 reading pages. Of those, 1,254 are tied to a catalog work, covering 613 distinct works.
- **Translations.** New English translations by Eosphoros Press already on the preview include Kierkegaard's *Fear and Trembling* and *The Sickness unto Death*, and the Mesopotamian ritual *Maqlû* (from Tallqvist's 1895 edition). Twenty-nine reading pages on the preview are credited to Eosphoros Press. A complete draft of Kierkegaard's *Either/Or*, from the Danish, is in hand and still being proofread; it is not published yet. English drafts of Heidegger's *Being and Time* and Widman's 1599 *Faust Book* (Parts I–III) are also in the press files and are not yet hosted.
- **Audiobooks.** Twenty-two works have audiobook records on the site (including public-domain recordings such as LibriVox, where we host or link them). Twelve of those works include a computer-voice reading we made ourselves.
- **Euclid Study Companion.** A study guide to Euclid's *Elements*, following Heath's 1908 translation, with walkthroughs tagged to the Missouri Learning Standards for Geometry. What is built so far is Book I's first principles and propositions I.1–I.26. The companion is designed to cover all thirteen books (465 propositions); later books are not built yet.
- **Venn / class-logic checker.** A local Python tool that checks whether a conclusion follows from class-logic premises by enumerating compartments, not by guesswork. It is used while editing. It is not a public page on the preview.
- **Cuneiform wedge generator.** A parametric tool that draws our own Neo-Assyrian signs from wedge primitives, without an outside cuneiform font. We have used it for tablet mockups, including *Maqlû*. It is not a public web app.

## Tech stack

The preview is an [Astro](https://astro.build) site with [Supabase](https://supabase.com) for accounts and related data, deployed to [Cloudflare Pages](https://pages.cloudflare.com).
