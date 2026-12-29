# Deploy checklist (когда будет доступ к её GitHub)

## Identity проверка

- [ ] README URL badge `github.com/tatiana-griniuk/qa-automation-samples` - поменять на реальный handle
- [ ] Portfolio URL `tatiana-griniuk.vercel.app` - подтвердить что это её URL после деплоя портфолио
- [ ] LinkedIn URL `linkedin.com/in/tatiana-griniuk` - реальный

## GitHub

1. Создать публичный репо `github.com/<её-handle>/qa-automation-samples`
2. Локально
   ```
   cd tatiana-qa-automation-samples
   git init
   git branch -M main
   git add .
   git -c user.name="Tatiana Griniuk" -c user.email="<её email>" commit -m "initial commit"
   git remote add origin https://github.com/<её-handle>/qa-automation-samples.git
   git push -u origin main
   ```

## GitHub Actions

Первый пуш автоматически запустит workflow `.github/workflows/tests.yml`. Проверить

- [ ] Actions tab → первый run прошёл зелёным
- [ ] badge в README (SVG от actions) показывает passing после 2-3 минут

Если failing - открыть лог, обычно связано с chromium install или Node version mismatch, фиксить в yml.

## Pin на профиле

После пуша зайти в her GitHub profile → Customize your pins → закрепить `qa-automation-samples` как featured repo.
