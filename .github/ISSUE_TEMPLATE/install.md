name: Не устанавливается
about: Установщик ругается, SmartScreen, Figma не находится
labels: поддержка
body:
  - type: input
    id: os
    attributes:
      label: Версия Windows и Figma
      placeholder: Windows 11 24H2, Figma Desktop 126.13.7
    validations:
      required: true
  - type: textarea
    id: problem
    attributes:
      label: Что происходит
      description: какой текст показывает установщик или SmartScreen
    validations:
      required: true
  - type: textarea
    id: checks
    attributes:
      label: Что уже проверено
      value: |
        - размер архива 54 448 байт, SHA-256 из CHECKSUMS.txt совпадает
        - Figma полностью закрыта перед запуском установщика
        - SmartScreen: «Все равно запустить» нажато
