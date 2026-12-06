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
