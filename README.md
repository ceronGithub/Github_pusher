# GitHub Uploader (Android)

Mag-upload ng files / folder (via ZIP) sa GitHub galing sa phone.

## A. Gumawa ng repo (kung wala pa)
1. Buksan ang github.com sa Chrome at mag-login.
2. Menu (☰) -> New repository.
3. Ilagay ang pangalan, piliin ang Public o Private.
4. I-check ang "Add a README file".
5. Create repository.

## B. Gumawa ng token
Shortcut: sa loob mismo ng app, i-tap ang "Paano gumawa ng token?" > "Gumawa ng token sa GitHub".
O i-type sa Chrome: github.com/settings/personal-access-tokens/new
1. Chrome menu (⋮) -> i-on ang Desktop site.
2. GitHub: profile picture -> Settings.
3. Scroll sa pinakababa -> Developer settings.
4. Personal access tokens -> Fine-grained tokens -> Generate new token.
5. Token name (hal. phone-uploader), Expiration (30/90 days),
   Repository access: Only select repositories -> piliin ang repo mo.
6. Permissions -> Repository permissions -> Contents: Read and write.
7. Generate token. I-copy agad (github_pat_...). Isang beses lang ipinapakita.

## C. Buksan ang app
1. I-extract ang zip sa Files app.
2. Buksan ang index.html sa Chrome.
3. (Optional) Chrome menu -> Add to Home screen.

## D. Ilagay ang settings
- Personal Access Token: i-paste ang token.
- Repo: username/repository
- Branch: main (o ibang branch)
- Folder sa repo: blangko = root, o hal. src/
- I-check ang "Tandaan ang token" para hindi na mag-paste ulit.

## E. Pumili ng ia-upload
- Files: isa o maraming file.
- Folder: hindi suportado ng Chrome Android (flat ang upload). Gamitin ang ZIP.
- ZIP: naka-check ang "I-extract ang ZIP" para ma-upload ang laman na may folder structure.
- Pwedeng ulit-ulitin ang pagpili; nag-iipon ang listahan. Gamitin ang ✕ para alisin ang ayaw.

## F. Mag-push
1. Palitan ang Commit message kung gusto.
2. Tap "Upload N file(s)".
3. Hintayin ang berdeng ✔ sa log (pula ✖ = may error, nakasulat ang dahilan).
4. Buksan ang link sa dulo ng log para makita ang repo.

## G. Burahin ang file sa repo (hindi na kailangan ng PC)
1. Ilagay ang token, repo at branch (parehong settings sa taas).
2. Tap "Burahin ang file sa repo". Lalabas ang listahan ng lahat ng file sa branch na iyon.
3. I-type sa filter ang parte ng pangalan o folder (hal. `Dashboard/clo1a_reader`), saka i-check ang buburahin, o tap "Piliin lahat ng nakikita".
4. Palitan ang Commit message kung gusto, tap "Burahin ang N napili", at i-confirm.
5. Isang commit lang ito sa branch; mababawi pa sa Git history (git revert).
- Kailangan ng token na may Contents: Read and write sa repo na iyon.
- Ang buburahin ay file lang; kusang nawawala ang folder kapag wala nang laman.
- Hanggang 300 row ang ipinapakita; gamitin ang filter kung marami.

## Tungkol sa ZIP
- Naka-check ang "I-extract ang ZIP bago i-upload": binubuksan ang zip at ina-upload ang laman nito (may subfolders).
- Naka-uncheck: ang .zip file mismo ang ina-upload sa repo.
- I-check/uncheck BAGO piliin ang zip.

## Backup ng settings (lahat ng repo)
- Ang pangalan ng export file ay **`repo_branch.txt`** (hal. `Github_pusher_developer.txt`). Laman nito ang **lahat ng repo** mo: token, repo, branch, folder, expiration, at ang mga check (LF, sync, extract ZIP).
- **Awtomatiko:** kapag pinalitan mo ang **repo** o **branch** (at naka-check ang Tandaan ang token), sine-check ng app kung existing ang repo/branch. Kung oo, idinadagdag sa listahan at nagda-download ng bagong txt. Kapag existing na, ina-update lang. Hindi nabubura ang ibang repo. Nag-e-export din pagkatapos ng successful upload.
- Export settings: manual na export ng current na repo kasama ng lahat ng nasa listahan.
- Import settings: piliin ang txt, madadagdag/mau-update ang listahan sa phone, tapos lalabas ang **Pumili ng repo** — i-tap ang gagamitin. Kung isa lang ang repo sa file, kusang ilalagay. Gumagana pa rin ang lumang txt format.
- Hindi kayang palitan ng browser ang lumang file sa Downloads, kaya ang bago ay may kasamang lahat; burahin na lang ang luma.
- Plain text ang file; gumamit ng fine-grained token (1 repo, may expiration).

## Check repo (live)
- Lumalabas ang **Check repo :** na may `git clone -b branch https://github.com/owner/repo.git` basta may nakalagay na repo. Kusa itong nag-a-update habang pinapalitan mo ang repo o branch. Kapag blangko ang branch, gagamitin ang default branch ng repo. I-tap ang **Copy** para makopya.

## Status, banner at Check repo
- Habang nag-push, may 4 steps na may loading: **Uploading -> Committing -> Publishing -> Output**. Berdeng ✔ kapag tapos, pula ✖ kapag nagka-error.
- May banner sa taas ng log: berde kapag successful na-commit at na-publish, pula kapag nabigo, abuhin kapag walang pagbabago.
- Pagkatapos ng push, lalabas ang **Check repo :** na input na may `git clone -b branch https://github.com/owner/repo.git`. I-tap ang **Copy** para makopya.

## Detector: na-upload na ba ang ZIP?
- Pagkapili ng ZIP/files (kapag may token at repo na), kinukumpara ang bawat file sa laman ng branch sa GitHub. Kung lahat ay pareho na, lalabas ang banner na **"Naka-upload at na-commit na"** at naka-disable ang Upload button.
- Kung may pagkakaiba, ipapakita kung ilan ang bago, binago, at pareho na.
- Tinatandaan din sa phone ang bawat ZIP na na-push na (repo, branch, commit, petsa). Kapag pinili ulit, lalabas kung kailan ito huling na-upload, kahit wala pang token.
- Kapag naka-check ang sync (burahin), kasama sa tinitingnan ang mga file na buburahin.

## Branches at bagong branch
- **Branches / gumawa ng bagong branch**: ilista ang branches ng repo, i-tap ang gagamitin. O mag-type ng pangalan para gumawa ng bagong branch (galing sa branch na nasa field, o sa default).
- Kapag nag-upload ka sa branch na wala pa, magtatanong ang app kung gagawa ng branch mula sa default at ituloy ang upload.

## Pull Request
- Pagkatapos ng push sa branch na hindi default, lalabas ang **Pull Request**: base (default branch) at title (commit message). I-tap ang Gumawa para mag-open ng PR.
- Kapag may bukas nang PR para sa branch, ipapakita ang link nito.

## Preview ng pagbabago
- Kapag may token at repo, lalabas ang **Preview ng pagbabago** pagkapili ng files: listahan ng bago (+), binago (~), at buburahin (-).
- I-tap ang file para makita ang diff (berde = dagdag, pula = tanggal). Binary o napakalaking file ay hindi pino-preview.

## Token expiration
- Ilagay ang **Token expiration** (petsa na pinili mo nang gumawa ng token). Magbababala ang app kapag 14 araw o mas kaunti na lang, at kapag expired na.
- Hindi ito awtomatikong nababasa ng browser mula sa GitHub, kaya manual ang petsa. Kasama ito sa export/import settings.

## Mga error
- 401: mali o expired ang token.
- 404: mali ang repo/branch, o hindi napili ang repo sa token.
- 403: kulang ang permission (Contents: Read and write).
- 422: kadalasan mali ang branch name.

Huwag i-share ang token. Kung nakita ng iba, i-delete sa GitHub at gumawa ng bago.
Kahit public ang repo, kailangan pa rin ng token para mag-push.

## Paano mag-push (parang Git Bash)
- **Isang commit lang** ang lahat ng files (hindi na isang commit kada file). Ang Commit message mo ang gagamitin.
- **Skip ang walang pagbabago:** kung pareho na ang file sa repo, hindi ito isasama. Kung wala talagang nagbago, walang commit (parang "nothing to commit").
- **Folder:** ang laman ng pinili mong folder ang mapupunta sa root ng repo (hindi kasama ang pangalan ng folder), tulad ng pag-`git push` mula sa loob ng project folder.
- **.git at .gitignore:** hindi ina-upload ang `.git/` folder, at sinusunod ang `.gitignore` (kasama ang nasa subfolders) para sa Folder at ZIP.
- **Line endings:** naka-check ang "Gawing LF..." para hindi lahat ng text file ay lumabas na "binago" dahil sa CRLF ng Windows (tulad ng default ng Git sa Windows). Hindi ginagalaw ang binary files.
- **Pagbura (sync):** naka-uncheck bilang default. Kapag naka-check, buburahin sa repo (sa loob ng "Folder sa repo" kung meron) ang mga file na wala sa napili, pagkatapos mong kumpirmahin sa popup. Kapag naka-uncheck, walang buburahin.
- **Files na pinili isa-isa:** hindi sinasala ng .gitignore (ikaw ang pumili), pero pareho pa rin ang isang commit at ang skip ng walang pagbabago.
- **Bagong repo na wala pang commit:** file-by-file muna ang unang upload, tapos Git-style na sa susunod.
- Kailangang existing na ang branch. Hindi gumagawa ng bagong branch ang app.
- **ZIP:** kapag iisang folder lang ang pinakalabas sa loob ng ZIP (hal. ZIP na ginawa mula sa mismong folder, o "Download ZIP" ng GitHub), ang laman nito ang mapupunta sa root ng repo. Kapag may files na nasa labas ng folder o higit sa isang folder, hindi ito ginagalaw.

## Paano gamitin ang Github_pusher.zip (ang app mismo)
1. I-save ang zip sa computer o phone.
2. **I-extract ito.** Sa Windows: right-click -> Extract All. Huwag buksan ang `index.html` habang nasa loob pa ng zip viewer. Sa Android: i-extract sa Files app.
3. Buksan ang `index.html` sa **Chrome**.
4. Kung may luma ka nang kopya, palitan lang ang `index.html` ng bago at i-refresh ang page gamit ang Ctrl+F5.
5. Kung nawala ang settings, gamitin ang **Import settings** at piliin ang `gh-uploader-settings.txt` sa Downloads.

Laman ng zip: `index.html` (ang app), `README.md`, `PRIVATE_REPO_GUIDE.md`, `manifest.json`, `icon.svg`, at ang `.git` folder (puwedeng balewalain).

## Paano mag-upload gamit ang ZIP button
1. **Gumawa ng ZIP ng project.** Puwedeng i-zip ang mismong folder o ang mga laman nito. Kung iisang folder lang ang pinakalabas sa loob ng zip, tinatanggal ito para ang laman ang mapunta sa root ng repo.
2. **Ilagay ang settings:**
   - Personal Access Token: classic token na may `repo` scope (dagdagan ng `workflow` kung may `.github/workflows/`).
   - Repo: `owner/repo`.
   - Branch: existing na branch. Blangko = default branch ng repo.
   - Folder sa repo: blangko = root. Maglagay lang kung gusto sa subfolder (hal. `src`).
3. **Piliin ang ZIP.** Siguraduhing naka-check ang "I-extract ang ZIP bago i-upload" *bago* piliin ang zip. Kapag naka-uncheck, ang `.zip` file mismo ang ia-upload bilang isang file. Pindutin ang **ZIP** button at piliin ang file. Sa log makikita kung may nilaktawan (`.git` o nasa `.gitignore`).
4. **Suriin ang listahan.** Ang path na nakikita ay ang eksaktong path sa repo. Pindutin ang X para alisin ang ayaw isama, o "Alisin lahat ng napili" para magsimula ulit. Nag-iipon ang listahan kapag nagpili nang higit isang beses.
5. **Mga option:**
   - "Gawing LF ang line endings": iwang naka-check para hindi lahat ng text file ay lumabas na "binago" dahil sa CRLF ng Windows.
   - "Burahin sa repo ang files na wala sa napili (sync)": iwang naka-uncheck maliban kung buong project ang ZIP. May popup na magpapakita ng buburahin bago mag-proceed.
6. **I-upload.** Palitan ang Commit message kung gusto, tapos pindutin ang berdeng **Upload N file(s)**. Dito pa lang nagpu-push, hindi sa pagpili ng zip. Hintayin ang berdeng check sa log, hal. `Commit c385ead: 2 bago, 8 binago, 0 binura, 144 walang pagbabago`, kasama ang link sa commit at sa branch.
7. **Susunod na push:** gumawa ng bagong ZIP at ulitin ang hakbang 3 hanggang 6. Ang mga nagbago lang ang isasama sa commit.

### Mga paalala at problema
- Walang laman ang listahan: walang laman ang zip, o lahat ay nasa `.gitignore`.
- May extra na folder sa repo: may file sa labas ng pinakalabas na folder, o higit sa isang folder ang nasa root ng zip. I-zip ulit mula sa loob ng project.
- Hindi suportado ang zip na may password. Iwasan din ang napakalaking zip (ilang daang MB) dahil binabasa ito sa memory ng browser. May limitasyon ang GitHub na 100 MB bawat file.
- Mga error sa log: 401 (mali ang token), 403 (kulang ang permission, protektado ang branch, o kailangan ng `workflow` scope), 404 (mali ang repo o branch, o walang access), 422 (mali ang branch).
- Hindi gumagawa ang app ng bagong branch. Gumawa muna sa GitHub kung wala pa.
- Para sa private repo at repo ng ibang tao, tingnan ang `PRIVATE_REPO_GUIDE.md`.
