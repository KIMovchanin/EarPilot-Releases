# EarPilot

**An in-ear prompter for live lessons, workshops and talks.**

[**Download EarPilot.exe**](https://github.com/KIMovchanin/EarPilot-Releases/releases/latest/download/EarPilot.exe) · [Release notes](https://github.com/KIMovchanin/EarPilot-Releases/releases) · [Русский](#русский)

Windows 10 / 11 x64 · English and Russian · Bring your own OpenAI or Gemini API key for AI features

EarPilot reads a few words ahead in one earbud while you speak. When someone asks a question, it can pause the script, suggest a short answer and pick up a few words before you left off. A second window highlights the words you have spoken and the next cue.

<p align="center">
  <img src="media/lesson-en.png" width="59%" alt="EarPilot showing a sample lesson on density and an answer about steel and wood">
  <img src="media/subtitles-en.png" width="38.4%" alt="The matching transcript with the word steel highlighted">
</p>

*Example session about density. The script, question and answer are samples.*

### Your first session

1. **Download just the EXE.** Put it in a writable folder and launch it. EarPilot needs .NET Framework 4.8 and an internet connection for the first download, about 138 MB. Allow 500 MB of free space for setup. Extra voices and enhanced recognition download separately.
2. **Choose your language and audio.** Open **Settings**, select **English** or **Русский** at the top and click **Save**. Choose the lesson language below the script independently. In **Devices**, select your earbud and one or two microphones. Check the volume in **Reading**.
3. **Set up My voice.** Read for 15–30 seconds or import a recording of yourself. Check your profile in the room before enabling automatic questions. Background noise and overlapping voices can affect recognition.
4. **Start with a script.** Open a TXT file, paste text or use **Create with AI** to draft a lesson with examples and exercises. Choose **Adaptive lead**, **Sentence by sentence** or **Continuous reading**, then press **Start**.

### During a talk

| To do this | Use |
| --- | --- |
| Ask in any voice, including your own | **Space** outside an editor, **F8** or the play/pause button on a compatible headset |
| End a manual question early | Press the same control again |
| Skip an answer and return to the script | **Resume** |
| Pause playback and release the microphones | **Pause** |
| Jump to a specific word | Double-click it in **Subtitles** |

### AI and privacy

After setup, reading a prepared script works offline. To draft lessons or answer questions, add your API key under **Settings → OpenAI & Gemini**. You can choose a different provider, model and reasoning level for each task. Provider charges may apply. Check generated answers before using them.

Speech recognition and voice matching run on your computer. For answers, the selected service receives the transcribed question, up to three recent sentences from the script and up to 18 words you recently said, which can include names. For lesson drafts, it receives your lesson brief. Let participants know how their speech is used.

**Updates** · Close the app and put the new EXE in the same folder. Keep `settings`, `components`, `.env` and your lesson files.

**License** · Use requires a separate written agreement with the author. See the [license](LICENSE) and [third-party notices](THIRD-PARTY.txt).

---

## Русский

**EarPilot — суфлёр в наушнике для занятий, мастер-классов и выступлений.**

[**Скачать EarPilot.exe**](https://github.com/KIMovchanin/EarPilot-Releases/releases/latest/download/EarPilot.exe) · [История версий](https://github.com/KIMovchanin/EarPilot-Releases/releases) · [English](#earpilot)

Windows 10 / 11 x64 · Русский и английский · Для функций ИИ нужен свой ключ OpenAI или Gemini

Пока вы говорите, EarPilot подсказывает в один наушник несколько слов вперёд. Когда слушатель задаёт вопрос, программа может приостановить диктовку, подсказать короткий ответ и вернуться к тексту на несколько слов раньше. В отдельном окне видно, что вы уже произнесли и какая подсказка сейчас звучит.

<p align="center">
  <img src="media/lesson-ru.png" width="59%" alt="Урок о плотности с примером вопроса и ответа о стали и дереве">
  <img src="media/subtitles-ru.png" width="38.4%" alt="Субтитры к этому же уроку с подсветкой слова «тяжелее»">
</p>

*Пример занятия о плотности. Текст, вопрос и ответ подготовлены для демонстрации.*

### Первое занятие

1. **Скачайте только EXE.** Положите его в отдельную папку с правом записи и запустите. Нужны .NET Framework 4.8 и интернет для первой загрузки размером около 138 МБ. Оставьте на диске 500 МБ свободного места. Дополнительные голоса и расширенная модель распознавания загружаются отдельно.
2. **Выберите язык и устройства.** Откройте **Настройки**, выберите **Русский** или **English** вверху и нажмите **Сохранить**. Язык занятия задаётся отдельно под текстом. Во вкладке **Устройства** выберите наушник и один или два микрофона. Проверьте громкость во вкладке **Диктовка**.
3. **Настройте «Мой голос».** Прочтите текст в течение 15–30 секунд или загрузите запись своей речи. Перед автоматическим приёмом вопросов проверьте профиль в помещении. Шум и одновременная речь нескольких человек могут мешать распознаванию.
4. **Подготовьте текст.** Откройте TXT, вставьте свой текст или нажмите **Создать с ИИ**, чтобы получить черновик с примерами и заданиями. Выберите режим «Умное опережение», «По предложениям» или «Непрерывная диктовка» и нажмите **Начать**.

### Во время выступления

| Действие | Управление |
| --- | --- |
| Принять вопрос от любого человека, включая вас | **Пробел** вне поля ввода, **F8** или кнопка воспроизведения и паузы на совместимой гарнитуре |
| Завершить ручной приём вопроса раньше | Нажмите ту же кнопку повторно |
| Прервать ответ и вернуться к тексту | **Продолжить** |
| Приостановить диктовку и освободить микрофоны | **Пауза** |
| Перейти к нужному слову | Дважды щёлкните по нему в **Субтитрах** |

### ИИ и данные

После первой настройки готовый текст можно читать без интернета. Для создания занятий и ответов добавьте свой ключ в **Настройки → OpenAI и Gemini**. Для каждой задачи можно отдельно выбрать сервис, модель и уровень рассуждений. Сервис может взимать плату за запросы. Проверяйте ответы перед тем, как их озвучить.

Распознавание речи и сравнение голосов выполняются на компьютере. Для ответа выбранный сервис получает текст вопроса, до трёх последних предложений урока и до 18 слов вашей недавней реплики. В них могут быть имена. Для подготовки урока сервис получает описание занятия. Предупредите участников об обработке речи.

**Обновление** · Закройте приложение и поместите новый EXE в ту же папку. Сохраните `settings`, `components`, `.env` и свои тексты.

**Лицензия** · Для использования требуется отдельный письменный договор с автором. См. [условия использования](LICENSE) и [лицензии сторонних компонентов](THIRD-PARTY.txt).
