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

# Настройки приложения

Для начала посмотрим что лежит в нашей новой папке. 

## package.json

Основная конфигурация нашего проекта находится в файле `package.json`. Он представляет из себя json-объект. 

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

Зависимости, которые в нем используюется. В поле `dependencies` находятся зависимости, необходимые для сборки проекта. Например, `react`. В поле `devDependencies` находятся зависимости, необходимые только для разработки. Например, `eslint`. 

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


# Начало работы с React

Реакт компоненты пишутся либо через классы, либо через функции. Файл с компонентом должен иметь расширение `.tsx`

Пример функционального React-компонента

```
import React from 'react'

const MyComponent: React.FC = () => {
   return <div>Первое приложение</div>
}

export default MyComponent
```

Функцональный React-компонент на typescript представляет из себя стрелочную функцию. с указанием типа: `React.FC` = `React.FunctionalComponent`. В самом простейшем случае он возвращает просто html-код.

Для того, чтобы его использовать в другом месте, необходимо его импортировать и вставить в код. Например:

```
import React from 'react'
import MyComponent from './MyComponent'

const App: React.FC = () => {
   return <div><MyComponent /></div>
}

```

# Роутинг в React

Для написания одностраничного приложения на `React`, используется библиотека `react-router-dom`

Ставим библиотеку: `yarn add react-router-dom` и типы к ней `yarn add @types/react-router-dom --dev`

Основные компоненты, которые используются из `react-router-dom`:

`import { Router, Route, Link } from "react-router-dom";`

`Router` - обертка над компонентами. В нее добавляются роуты

`Route` - компонент для указания пути. Например:
`<Route path="/users/" component={Users} />`
указывает на то, что по роуту `/users` откроется компонент `Users`.
Но кроме того, по роуту `/users/users` тоже откроет тоже компонент `Users`.  Для того, чтобы это предотвратить, необходимо добавить роуту параметр `exact`:  

`<Route exact path="/users/" component={Users} />`

`Link` - компонент-ссылка, который оборачивает другой реакт-компонент, при клике на который мы переходим на другой клиентский урл. ссылка задается параметром `to`. Например:

`<Link to="/users">Список пользователей</Link>`

# Импорт стилей и картинок

Для импорта стилей в React, достаточно просто его импортировать:

```import './styles.css'``` 

Не забываем, что css-классы в React называются className

Для импорта картинок, импортируется их название и вставляется в jsx-элемент через фигурные скобки:

```
import image from './image.jpg'
...
<div>
   <img src={image}/>
</div>
```

# Prettier

Для поддержания единого codeStyle рекомендуется использовать библиотеку prettier. Которая автоматически форматирует код.

Для ее установки достаточно его установить:

`yarn add eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin --dev`

`yarn add prettier eslint-config-prettier eslint-plugin-prettier --dev`

Конфигурация prettier хранится в файле .prettierrc в корне проекта. Рекомендуется использовать единую конфигурацию. Хотя можно сделать и свою. (Например, в указанном ниже конфиге убираются все ; c помощью параметра `"jsxBracketSameLine": false,`)

```
{
  "arrowParens": "always",
  "semi": false,
  "bracketSpacing": true,
  "singleQuote": true,
  "jsxBracketSameLine": false,
  "trailingComma": "none",
  "printWidth": 80
}

```