# Copy Fonts Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Copy animeace.ttf, manga_master_bb.ttf, and comic_book.otf fonts into the Komikku app resources for translated text overlay rendering.

**Architecture:** Copy fonts into Android resources (app/src/main/res/font/) so they can be referenced as XML font resources.

**Tech Stack:** Gradle, Android Resource System

---

### Task 1: Create Destination Directory and Copy Fonts

**Files:**
- Create: `app/src/main/res/font/animeace.ttf`
- Create: `app/src/main/res/font/comic_book.otf`
- Create: `app/src/main/res/font/manga_master_bb.ttf`

**Step 1: Create font directory**
Create `app/src/main/res/font` in D:/Repos/komikku-translate/komikku if it doesn't exist.

**Step 2: Copy the font files**
Copy:
- D:/Repos/komikku-translate/TachiyomiAT/app/src/main/res/font/animeace.ttf -> D:/Repos/komikku-translate/komikku/app/src/main/res/font/animeace.ttf
- D:/Repos/komikku-translate/TachiyomiAT/app/src/main/res/font/comic_book.otf -> D:/Repos/komikku-translate/komikku/app/src/main/res/font/comic_book.otf
- D:/Repos/komikku-translate/TachiyomiAT/app/src/main/res/font/manga_master_bb.ttf -> D:/Repos/komikku-translate/komikku/app/src/main/res/font/manga_master_bb.ttf

**Step 3: Run verify command**
Run: `.\gradlew :app:mergeDebugResources` in `D:/Repos/komikku-translate/komikku`
Expected: Build succeeds, resource merging compiles without error.

**Step 4: Commit**
Run:
```bash
git add app/src/main/res/font/animeace.ttf app/src/main/res/font/comic_book.otf app/src/main/res/font/manga_master_bb.ttf
git commit -m "feat(translation): add overlay font assets"
```
