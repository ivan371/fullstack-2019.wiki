# Установка необходимых программ

Для начало необходимо установить пакетный менеджер yarn или npm

Инструкция по установке yarn https://yarnpkg.com/lang/ru/docs/install/
Инструкция по установке npm https://www.npmjs.com/get-npm

# Создание первой программы

После этого можно уже создать новое приложение с помощью create-react-app https://github.com/facebook/create-react-app

Это делается с помощью команд

`yarn create react-app my-app --typescript` или `npm init react-app my-app --typescript`

Не забываем добавлять префикс typescript. Мы же все-таки пишем приложение на typescript)

После этого наше первое приложение уже создано и можно его запускать.
Переходим в папку с нашим приложением и запускаем его командой `yarn start` или `npm start`
Страница с сайтом автоматически откроется в браузере

# Начало работы

Для начала посмотрим что лежит в нашей новой папке. 

## package.json

Основная конфигурация нашего проекта находится в файле `package.json`. Он представляе из себя json-объек. 

Пример файла `package.json`: 

```
{
  "name": "mipt-store",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "react": "^16.9.0",
    "react-dom": "^16.9.0"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build"
  },
  "devDependencies": {
    "eslint": "^6.4.0"
  }
}

```

В нем есть поле `scripts`. Там находятся скрипты для запуска/сборки/тестирования проекта. 

Зависимости, которые в нем используюстся. В поле `dependencies` находятся зависимости, необходимые для сборки проекта. Например, `react`. В поле `devDependencies` находятся зависимости, необходимые только для разработки. Например, `eslint`. 

Под каждой зависимостью указана версия пакета. Первая цифра версии - мажорная. При изменении мажорной версии, меняется обратная совместимость версий. Вторая цифра - минорная. При изменении минорной версии, добавляются новые фичи. Третья цифра меняется при фиксе мелких багов.

Для установки новых пакетов используется команда `yarn add react` (`npm install react`).
Для установки новых пакетов в `devDependencies` используется команда `yarn add react --dev`

Более-подробно https://docs.npmjs.com/files/package.json

## tsconfig.json

В нем хранится конфигурация typescript, используемая в приложении.

Пример файла `tsconfig.json`:
```
{
  "compilerOptions": {
    "target": "es5",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react"
  },
  "include": [
    "src"
  ]
}

```

Поле `compilerOptions` содержит параметры конфигурации.
Поле `include` содержит файлы, включенные в проект

Поле `target` внутри `compilerOptions` содержит версию javascript, в которую будут комплироваться typescript.
Поле `lib` внутри `compilerOptions` содержит библиотеки, которые поддерживает typescript.

Для запуска компилятора используется команда tsc. Для ее установки необходимо поставить typescript глобально 
`npm install -g typescript`

Более-подробно https://www.typescriptlang.org/docs/handbook/tsconfig-json.html



