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

## Tungkol sa ZIP
- Naka-check ang "I-extract ang ZIP bago i-upload": binubuksan ang zip at ina-upload ang laman nito (may subfolders).
- Naka-uncheck: ang .zip file mismo ang ina-upload sa repo.
- I-check/uncheck BAGO piliin ang zip.

## Backup ng settings (token/repo)
- Export settings: nagse-save ng gh-uploader-settings.txt sa Downloads (token, repo, branch, folder).
- Auto: pagkatapos ng successful upload, kusang nagda-download ng txt kapag nagbago ang settings.
- Import settings: piliin ang txt para mapuno ulit ang fields (hal. pagkatapos mag-reinstall o mag-clear ng data).
- Plain text ang file; gumamit ng fine-grained token (1 repo, may expiration).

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
