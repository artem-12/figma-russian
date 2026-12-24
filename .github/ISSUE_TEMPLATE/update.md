name: После обновления Figma
about: Перевод пропал или часть строк на английском после обновления
labels: поддержка
body:
  - type: input
    id: figma
    attributes:
      label: Новая версия Figma
      placeholder: 127.4.1
    validations:
      required: true
  - type: textarea
    id: problem
    attributes:
      label: Что пропало или не перевелось
      description: какие экраны/меню/панели остались на английском
    validations:
      required: true
  - type: textarea
    id: checks
    attributes:
      label: Что уже проверено
      value: |
        - установщик запущен повторно после обновления
        - что ответил установщик («Готово» или сообщение об изменении строк)
        - Figma перезапущена после установки
