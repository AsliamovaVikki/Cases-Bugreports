# BR_REG_01 — Помилка валідації поля email 

ID: BR_REG_01
severity: 🟥 CRITICAL

> [!preconditions] 
>  - Користувач виконує TC_REG_01
>


| Step | Action                                | Expected Result                  | Actual result                              |
| ---- | ------------------------------------- | -------------------------------- | ------------------------------------------ |
| 1    | Користувач виконує 1 крок з TC_REG_02 | ❌ Помилка `Invalid email format` | ❌ порожнє вікно з помилкою                 |
| 2    | Користувач виконує 2 крок з TC_REG_02 | ❌ Помилка `Invalid email format` | ❌ порожнє вікно з помилкою                 |
| 3    | Користувач виконує 3 крок з TC_REG_02 | ❌ Помилка `Invalid email format` | ✅ Email прийнято, форма не показує помилок |

## Attachments

- videos: [Jam_video](https://jam.dev/c/fbbb748f-faf2-4ae2-901c-2ca8fbf3301a)

<span style="background:#ff4d4f">waiting for fix</span> 

---

# BR_REG_02 — Помилка валідації поля дати народження

ID: BR_REG_02
severity: 🟩 low

> [!preconditions] 
>  - Користувач виконує TC_REG_01
>


| Step | Action                                | Expected Result                                                      | Actual result                                          |
| ---- | ------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------ |
| 1    | Користувач виконує 3 крок з TC_REG_05 | ❌ Неможливо вибрати / з’являється помилка (не коректний формат дати) | ❌ з’являється помилка (Customer must be 18 years old.) |

## Attachments

- videos: [Jam_video](https://jam.dev/c/e01e1615-2398-4bae-b984-f647390fc65f)

<span style="background:#ff4d4f">waiting for fix</span> 

---

# BR_REG_03 — Помилка Адаптивності форми

ID: BR_REG_03
severity: 🟩 low

> [!preconditions] 
>  - Користувач виконує TC_REG_01
>


| Step | Action                                | Expected Result                    | Actual result         |
| ---- | ------------------------------------- | ---------------------------------- | --------------------- |
| 1    | Користувач виконує 1 крок з TC_REG_08 | ✅ Усі поля видно, вони не обрізані | ❌ не вміщається текст |


## Attachments

- screenshots: [Jam_screenshots](https://jam.dev/c/67c27d00-68d1-48a8-b599-f11bdc688ace)

<span style="background:#ff4d4f">waiting for fix</span> 
