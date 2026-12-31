# EarPilot 2.0

**An in-ear prompter for lessons, workshops and talks.** EarPilot reads ahead while you speak, pauses for questions and can suggest a short answer in your earpiece. Once you finish, the script picks up a few words before the interruption.

[**Windows x64 · EXE**](https://github.com/KIMovchanin/EarPilot-Releases/releases/latest/download/EarPilot.exe) · [**Android ARM64 · APK**](https://github.com/KIMovchanin/EarPilot-Releases/releases/latest/download/EarPilot-arm64.apk) · [Release notes](https://github.com/KIMovchanin/EarPilot-Releases/releases/latest) · [Русский](#русский)

| Platform | Getting started |
| --- | --- |
| Windows 10 version 2004 or later, Windows 11 · x64 | Put `EarPilot.exe` in a writable folder of its own. Run it there. The .NET runtime is included. |
| Android 9 or later · ARM64 | Install `EarPilot-arm64.apk` on the phone. Approve installation from your browser or file manager if prompted. Start the session with the app open. |

Download just the file for your device. Use of EarPilot requires a [written agreement](LICENSE). The speech models for one language download on first use over HTTPS, about 92–97 MB on Windows or 68–74 MB on Android. Extra voices are optional.

<p align="center">
  <img src="media/lesson-en.png" width="69%" alt="Windows lesson editor, speed and question controls">
  <img src="media/subtitles-en.png" width="28%" alt="Separate Windows subtitle window following a lesson about density">
</p>

### Set up your first lesson

1. Connect an earpiece. Under **Settings → Devices**, choose your output and microphone. On Android, allow microphone access, nearby devices for Bluetooth and notifications for lock-screen controls. Choose a microphone at the start of each session. Two microphones are possible only if the device exposes independent audio streams.
2. Choose a **lesson language** in the editor. Change the interface language separately in **Settings → App**. In **Reading**, choose a voice for the lesson and either reuse it for answers or pick a second one. Adjust the two speeds and preview the voice in your earpiece.
3. Open **My voice**. Record yourself or import a clean recording of just your voice. Use your usual microphone and mix questions with explanations at different volumes. Try 30–60 seconds. The app can use up to five minutes of speech per sample. Add examples later or delete the profile here.
4. **Open file** reads TXT, Markdown, PDF, Word DOC and DOCX, RTF and ODT. You can also paste a script. On Windows, a `topic.txt` beside the EXE opens at startup. Text-based PDFs work without Word or an online conversion service. Scans and photos need OCR elsewhere. Complex layouts may need editing.
5. To use AI, open **Settings → AI models** and enter a provider API key. Select OpenAI, Google Gemini, Anthropic or Mistral separately for lesson generation and live answers. The two selections can match. **Create with AI** takes a topic and level, optional prior material and a textbook or curriculum. A request covers 1–25 minutes and includes examples, exercises and solutions. Check the draft and save a copy as TXT.
6. Press **Start**. On Android, leave the session running and lock the screen. The ongoing notification controls the session. Disconnecting the selected output pauses it. Use **Stop** to end it.

### During a talk

| Action | Behavior |
| --- | --- |
| Adaptive lead | Hear a few words ahead. If you digress, EarPilot waits until you return to the script. |
| Sentence by sentence | Hear one sentence, then repeat it before the next. |
| Continuous reading | Read at a steady pace. **Next** can release a cue when you paraphrase in an adaptive mode. |
| Subtitles | Gray marks your progress. The highlighted word is the cue. Tap a word to jump or return to the current word. Windows can pin the separate window. |
| Automatic questions | With a voice profile, another speaker can interrupt the cue. EarPilot checks whether the speech sounds like a question before sending it. |
| Ask a question | Tap the microphone, use **Space** outside an editor, **F8**, or a supported headset's pause button. This accepts your voice too. Wait for a pause or press again to finish. You can also type. |
| Resume, Cancel or Pause | **Resume** interrupts an answer and returns to the script. **Cancel** or **Esc** cancels the current question or answer. **Pause** releases the microphone and keeps your place. **Stop** returns to the beginning. |

<p align="center">
  <img src="media/phone-en.png" width="30%" alt="Opening a script on Android">
  <img src="media/subphone-en.png" width="30%" alt="Live subtitles and question controls on Android">
</p>

### Voices, recognition and costs

- **System** uses voices available on your device. Some require a network connection. **Local neural** offers Piper Irina or LJ (about 21 MB per language) and Supertonic 3 (about 129 MB once for both languages, F1–F5 and M1–M5). Pick a voice, select **Install**, then preview it. Review each model's [terms](THIRD-PARTY.txt).
- **Cloud AI** uses an AI-generated OpenAI Realtime voice. It sends the phrases being read to OpenAI and charges the OpenAI account separately. A generated voice can change the wording. For exact wording, start with a local voice.
- **Recognition** uses a compact Vosk model, Silero VAD and WeSpeaker locally. The optional larger Vosk model checks phrases in parallel when resources allow. The English pack is about 131 MB and the Russian pack about 1.94 GB. For an older phone, start with fast recognition, one phone microphone and a local or offline system voice.
- Experimental **Personal VAD 2.0** adds a local speaker signal with a 4.8 MB download. It was trained without Russian. Add a new sample to older profiles to use it. It pauses when the phone signals heat or power saving. Background noise, simultaneous speech and Bluetooth routing can affect recognition. Use **My voice** to check and tune the threshold.
- The list can be refreshed with your own key. Known dates are sorted newest first. Unknown dates preserve list positions. Displayed USD rates are standard text input and output per million tokens, excluding special tiers and discounts. Unavailable data is labeled. Check your provider for the actual charge. Replies depend on the network, model and provider queue.

### Privacy and updates

Microphone processing stays on the device. The app keeps an encrypted voice profile and optional encrypted keys. There is no lesson history. AI answers send the question, up to three recent script sentences and a short recent teacher utterance, which can include names. Generation sends the form fields. Inform participants and use services appropriate for your material. Check AI answers before repeating them.

**Settings → App → Check for updates** compares the current version with the latest stable GitHub release. The app asks before downloading an installer and verifies its size and SHA-256. Android also asks for installation approval. Windows keeps the previous EXE in `updates/EarPilot.previous.exe` from version 2.0.1 onward. If the 2.0.0 updater leaves a `.update` file, close EarPilot, download the latest EXE from this page and replace only `EarPilot.exe` in the same folder. Keep `settings` and `components` in place. The optional `.env` file is plain text and takes precedence on startup. Keep it private.

## Русский

**EarPilot подсказывает текст в один наушник во время уроков, мастер-классов и выступлений.** Программа читает на несколько слов вперёд, приостанавливает диктовку на время вопроса и может подсказать короткий ответ. Затем она возвращается к тексту с небольшим повтором.

[**Windows x64 · EXE**](https://github.com/KIMovchanin/EarPilot-Releases/releases/latest/download/EarPilot.exe) · [**Android ARM64 · APK**](https://github.com/KIMovchanin/EarPilot-Releases/releases/latest/download/EarPilot-arm64.apk) · [Описание выпуска](https://github.com/KIMovchanin/EarPilot-Releases/releases/latest)

| Платформа | Как запустить |
| --- | --- |
| Windows 10 версии 2004 и новее, Windows 11 · x64 | Положите `EarPilot.exe` в отдельную папку с правом записи и запустите. Среда .NET уже внутри. |
| Android 9 и новее · ARM64 | Скачайте на телефон `EarPilot-arm64.apk` и установите. Если Android запросит разрешение на установку из браузера или файлового менеджера, подтвердите его. Начинайте занятие при открытом приложении. |

Достаточно одного файла для вашего устройства. Для использования EarPilot нужен [письменный договор](LICENSE). При первом запуске по HTTPS загрузятся модули распознавания для одного языка. На Windows это около 92–97 МБ, на Android около 68–74 МБ. Дополнительные голоса скачиваются по вашему выбору.

<p align="center">
  <img src="media/lesson-ru.png" width="69%" alt="Редактор урока, управление диктовкой и вопросы в Windows">
  <img src="media/subtitles-ru.png" width="28%" alt="Окно субтитров с выделенным словом в примере о плотности">
</p>

### Первое занятие

1. Подключите наушник. В разделе **Настройки → Устройства** выберите, куда выводить звук и откуда его принимать. На Android разрешите доступ к микрофону, устройствам поблизости для Bluetooth и уведомлениям для управления с экрана блокировки. Перед каждым занятием телефон предложит выбрать микрофон. Два микрофона работают, если устройство выдаёт два независимых потока.
2. Укажите **язык занятия** в редакторе. Язык интерфейса меняется отдельно в разделе **Настройки → Приложение**. В разделе **Диктовка** можно прослушать голос для текста, оставить его для ответов или выбрать второй. Скорости текста и ответа настраиваются отдельно.
3. Откройте **Мой голос**. Запишите себя или загрузите запись без чужих реплик. Начните с 30–60 секунд речи. Используйте привычный микрофон, задайте пару вопросов, объясните что-нибудь тихо и громко. За один раз программа обработает до пяти минут речи. Профиль можно дополнить позже или удалить.
4. Нажмите **Открыть файл** или значок папки. Поддерживаются TXT, Markdown, текстовые PDF, Word DOC и DOCX, RTF и ODT. Текст можно вставить из буфера. В Windows файл `topic.txt` рядом с EXE открывается при запуске. Оформление Markdown удаляется. Сложную вёрстку стоит проверить вручную. Сканам и фотографиям потребуется предварительное распознавание.
5. Для функций ИИ откройте **Настройки → Модели ИИ** и введите ключ. Для занятия и ответов можно независимо выбрать OpenAI, Google Gemini, Anthropic или Mistral, модель и доступный уровень рассуждений. Допускается один и тот же выбор в обеих секциях. В разделе **Создать с ИИ** укажите тему и уровень. По желанию добавьте пройденный материал, учебник, страну или стандарт. Генератор составляет блок на 1–25 минут с теорией, примерами, заданиями и решениями. Проверьте результат и сохраните его в TXT.
6. Нажмите **Начать**. На Android после старта можно выключить экран и управлять занятием из уведомления. При отключении выбранного наушника сессия ставится на паузу. Чтобы закончить, нажмите **Стоп**.

### Во время занятия

| Действие | Что происходит |
| --- | --- |
| Умное опережение | Подсказка звучит на несколько слов вперёд. При отступлении программа ждёт возвращения к тексту. |
| По предложениям | Вы слышите одно предложение и повторяете его перед следующим. |
| Непрерывная диктовка | Текст звучит в заданном темпе. В адаптивных режимах кнопка «Дальше» даёт следующую подсказку, если вы пересказали фразу своими словами. |
| Субтитры | Серым отмечено прочитанное, цветом выделено слово в наушнике. Нажмите на слово для перехода. В Windows окно можно закрепить поверх остальных. |
| Автоматические вопросы | После настройки профиля чужая речь приостанавливает подсказку. Перед отправкой программа проверяет, похожа ли реплика на вопрос. |
| Задать вопрос | Нажмите микрофон, **Пробел** вне поля ввода, **F8** или паузу на совместимой гарнитуре. Вручную принимается и ваш голос. Дождитесь тишины или нажмите ещё раз, чтобы закончить. Можно ввести вопрос с клавиатуры. |
| Продолжить, отмена и пауза | **Продолжить** прерывает ответ и возвращает к тексту. **Отмена** или **Esc** прерывают текущий вопрос или ответ. **Пауза** освобождает микрофон и сохраняет позицию. **Стоп** возвращает в начало. |

<p align="center">
  <img src="media/phone-ru.png" width="30%" alt="Текст занятия в EarPilot на Android">
  <img src="media/subphone-ru.png" width="30%" alt="Субтитры и кнопка вопроса на Android">
</p>

### Озвучка, распознавание и стоимость

- **Системный голос** берётся из доступных на устройстве. Некоторым голосам нужен интернет. **Локальный ИИ** предлагает Piper Irina или LJ (около 21 МБ на язык) и Supertonic 3 (около 129 МБ на оба языка, голоса F1–F5 и M1–M5). Выберите голос, нажмите «Установить» и прослушайте пример. У каждой модели [свои условия](THIRD-PARTY.txt).
- **Облачный ИИ** использует синтезированный голос OpenAI Realtime. Озвучиваемые фразы передаются в OpenAI. Оплата списывается с аккаунта OpenAI отдельно. Облачный голос может менять формулировки. Если важна дословная диктовка, начните с локального голоса.
- **Распознавание** работает на устройстве с помощью Vosk, Silero VAD и WeSpeaker. Расширенная модель Vosk по желанию уточняет фразы параллельно, если хватает ресурсов. Английская загрузка занимает около 131 МБ, русская около 1,94 ГБ. Для телефона со старой батареей начните с быстрого режима, встроенного микрофона и локального или автономного системного голоса.
- Экспериментальный **Personal VAD 2.0** добавляет локальную проверку принадлежности речи. Это разовая загрузка 4,8 МБ. Русского языка в обучении не было. Если профиль создан в старой версии, дополните его новым образцом. При нагреве телефона или в режиме энергосбережения дополнительная модель приостанавливается. В шуме и при одновременных репликах возможны ошибки. Проверьте разделение голосов в «Мой голос» и при необходимости настройте порог.
- Обновляйте список моделей по своему ключу. Модели с известными датами идут от новых к старым. При неизвестной дате сохраняется позиция в списке. Указаны стандартные цены в долларах США за миллион текстовых токенов на входе и выходе, без учёта скидок и специальных тарифов. Если данных нет, программа это показывает. Точную сумму определяет провайдер. Задержка ответа зависит от сети, модели и очереди сервиса.

### Данные и обновления

Звук микрофона обрабатывается на устройстве. Профиль голоса и запомненные ключи шифруются. Истории занятий нет. Для ответа выбранному провайдеру передаются вопрос, до трёх недавних предложений урока и короткая недавняя реплика преподавателя. В ней могут быть имена. При генерации передаются поля формы. Предупредите участников и выбирайте сервис с учётом содержания занятия. Проверяйте ответы ИИ перед озвучиванием.

В разделе **Настройки → Приложение → Проверить обновления** программа сверяет версию с последним стабильным выпуском GitHub. Загрузка начинается после подтверждения. Программа сверяет размер и SHA-256. На Android установку также подтверждает пользователь. Начиная с 2.0.1 Windows-версия сохраняет копию предыдущего EXE в `updates/EarPilot.previous.exe`. Если после обновления из 2.0.0 остался файл `.update`, закройте EarPilot, скачайте свежий EXE со страницы релиза и замените только `EarPilot.exe` в той же папке. Оставьте `settings` и `components` на месте. Необязательный файл `.env` хранится в открытом виде и имеет приоритет при запуске. Не передавайте его другим людям.
