# Gabay: Private repo at repo ng ibang tao

Ang README.md ay para sa sarili mong repo (public). Ito naman ay para sa:
- **Private repo** (sarili mo)
- **Repo ng ibang tao** kung saan ikaw ay collaborator
- **Repo ng organization** (team/kumpanya)

Hindi hardcoded ang app sa isang repo. Kahit anong repo at branch ang nilagay mo sa mga field, doon ito mag-a-upload, basta may **write access** ka at tama ang **token**.

---

## 1. Dalawang bagay ang kailangan

Para makapag-push, dapat pareho itong totoo:

1. **Ikaw (ang GitHub account) ay may write access sa repo.**
   - Sarili mong repo: meron na.
   - Repo ng iba o org: kailangan kang bigyan ng **Write**, **Maintain**, o **Admin** role.
2. **Ang token mo ay pinapayagan sa repo na iyon.**
   - Hindi nagdadagdag ng access ang token. Kung ano lang ang kaya ng account mo, iyon lang ang kaya ng token.

Kapag kulang ang isa, 403 o 404 ang lalabas sa log.

---

## 2. Aling token ang gagamitin

| Sitwasyon | Classic token | Fine-grained token |
|---|---|---|
| Sariling public repo | Oo (`repo` o `public_repo`) | Oo |
| Sariling private repo | Oo (`repo`) | Oo (piliin ang repo, Contents: Read and write) |
| Repo ng ibang tao (ikaw ay collaborator) | **Oo (`repo`)** | Karaniwang **hindi** gumagana |
| Org repo | Oo (`repo`), kung hindi ito ipinagbawal ng org | Oo, kung pinayagan ng org (maaaring kailangan ng approval) |

Ayon sa GitHub docs, may limitasyon pa ang fine-grained token sa pag-contribute sa repo kung saan collaborator ka lang. Maaaring magbago ito, pero sa ngayon, **classic token ang pinakamadaling gamitin** para sa repo ng ibang tao.

---

## 3. Gumawa ng Classic token

1. Sa Chrome, buksan ang **github.com/settings/tokens** (i-on ang Desktop site kung nasa phone).
   - Landas: Profile picture → Settings → Developer settings → Personal access tokens → **Tokens (classic)**.
2. **Generate new token → Generate new token (classic)**.
3. **Note:** hal. `phone-uploader`.
4. **Expiration:** 30 o 90 days (mas ligtas kaysa "No expiration").
5. **Select scopes:**
   - I-check ang **`repo`** (full control, kasama ang private repos). Kusa nang naka-check ang mga sub-scope nito.
   - I-check din ang **`workflow`** kung may ia-upload kang files sa loob ng `.github/workflows/`. Kung wala, hindi ito kailangan.
6. **Generate token** at i-copy agad ang `ghp_...` (isang beses lang ipinapakita).
7. **Kung org repo:** sa listahan ng tokens, i-tap ang **Configure SSO** sa tabi ng token, tapos **Authorize** sa org. Kung hindi, 403 ang lalabas.

---

## 4. Repo ng ibang tao (collaborator)

1. Sabihin sa owner ng repo na i-invite ka bilang collaborator na may **Write** access.
   - Para sa owner: Repo → Settings → Collaborators → Add people.
2. **Tanggapin ang invitation.** May email, o buksan ang `github.com/OWNER/REPO/invitations`, o ang bell icon sa GitHub.
   - Hangga't hindi mo tinatanggap, wala kang access at 404 ang lalabas.
3. Gamitin ang **Classic token** (`repo` scope) sa Section 3.
4. Sa uploader, ilagay ang `OWNER/REPO` (ang owner ng repo, hindi ang username mo).

---

## 5. Organization repo

1. Dapat ikaw ay member o collaborator ng org na may **Write** access o mas mataas sa repo.
2. **SSO:** kung gumagamit ng SAML SSO ang org, i-authorize ang token (Section 3, hakbang 7).
3. **Classic token na bawal sa org:** puwedeng ipagbawal ng org owner ang classic tokens. Kung 403 ang lalabas at may mensaheng tungkol sa policy, magtanong sa org owner.
4. **Fine-grained token (kung pinapayagan):**
   - Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
   - **Resource owner:** piliin ang organization (hindi ang sarili mong account).
   - **Repository access:** Only select repositories → piliin ang repo.
   - **Repository permissions → Contents: Read and write.**
   - Kung may approval ang org, "pending" ang token hanggang ma-approve ng admin. Hanggang doon, read-only sa public resources lang ito.

---

## 6. Sarili mong private repo

Pinakamadali: **Classic token na may `repo`** (Section 3). Gagana ito sa lahat ng repo mo.

Kung gusto mo ng mas limitado (isang repo lang):
1. Fine-grained tokens → Generate new token.
2. **Resource owner:** ikaw.
3. **Repository access:** Only select repositories → piliin ang repo.
4. **Repository permissions → Contents: Read and write.**

---

## 7. Ilagay sa uploader

| Field | Ilalagay |
|---|---|
| Personal Access Token | Ang `ghp_...` o `github_pat_...` |
| Repo | `owner/repository`, hal. `ceronGithub/BMWW_website` (puwede ring i-paste ang buong link) |
| Branch | Pangalan ng **existing** na branch. Blangko = default branch ng repo |
| Folder sa repo | Blangko = root, o hal. `src/` |

Pagkatapos, piliin ang files o ZIP, i-tap ang **Upload**, at hintayin ang berdeng ✔ sa log.

---

## 8. Branch protection

Kung protektado ang branch (hal. "Require a pull request before merging"), hindi ka makakapag-push nang diretso at 403 o 422 ang lalabas.

Mga paraan:
- Mag-upload sa ibang branch na hindi protektado (gumawa muna ng branch sa GitHub).
- Hilingin sa admin na payagan ka sa branch rules.
- Pagkatapos mag-upload sa ibang branch, gumawa ng Pull Request sa GitHub.

Hindi gumagawa ng bagong branch ang app, kaya dapat existing na ang branch.

---

## 9. Bago mag-upload: tingnan kung may access ka

1. Buksan ang `https://github.com/OWNER/REPO` sa Chrome habang naka-login.
2. Kung **404** sa private repo, wala kang access (hindi pa tinatanggap ang invite, o mali ang pangalan).
3. Kung bumukas ito, tingnan ang branch dropdown at siguraduhing nandoon ang branch na gagamitin mo.

---

## 10. Mga error at solusyon

| Error | Karaniwang dahilan | Gawin |
|---|---|---|
| 401 | Mali, expired, o binago ang token | Gumawa ng bagong token |
| 403 | Kulang ang permission, hindi na-authorize sa SSO, ipinagbawal ng org ang token, o protektado ang branch | I-check ang Sections 3, 5, 8 |
| 404 | Mali ang `owner/repo`, hindi tinanggap ang invite, o hindi kasama ang repo sa fine-grained token | I-check ang Sections 4 at 9 |
| 409 | Nagka-conflict ang magkakasunod na commit | Kusang nagre-retry ang app. Kung tuloy pa rin, ulitin ang upload |
| 422 | Mali ang branch name, o hindi tugma ang sha ng file | Ayusin ang branch. Kusang nagre-retry ang app sa sha |
| Fetch error / "ISO-8859-1" | May invisible character sa pinaste na token | Naayos na ito sa app, kusang nililinis ang token |

---

## 11. Seguridad

- Huwag i-share ang token. Kung nakita ng iba, i-delete sa GitHub at gumawa ng bago.
- Gumamit ng expiration at i-delete ang token kapag hindi na kailangan.
- Ang classic token na may `repo` ay may access sa **lahat** ng repo mo (at sa org repos na may access ka). Kung ayaw mo nito, gumamit ng fine-grained token para sa sarili o org repo.
- Plain text ang "Export settings" file (kasama ang token). Itago ito nang maayos.
