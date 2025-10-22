## LeadForm — архитектура

LeadForm — многошаговая форма с централизованной валидацией, масками ввода и серверной проверкой. Ниже описаны модули, контракты и сценарии использования.

### Цели
- Централизованная валидация (детерминированная, переиспользуемая, тестируемая)
- Маски и нормализация значений перед отправкой
- Прозрачная навигация по шагам и фокус на первом невалидном поле
- Серверная проверка на blur и при переходах/отправке
- Масштабируемость: добавление полей и шагов без изменений ядра


## Состав модулей

- Компонент (view): `src/components/atoms/lead-form.tsx`
  - Отображает поля, прогресс и навигацию
  - Вся бизнес-логика инкапсулирована в хуке

- Хук: `src/hooks/use-lead-form.ts`
  - Состояние: `values`, `errors`, `touched`, `serverOk`, `fieldValidating`, `highlighted`, текущий шаг
  - Мягкая проверка шага (soft): подсветка и фокус на первом пустом/невалидном поле без показа ошибок для пустых полей
  - Локальная валидация при переходе/submit; серверная — на blur (input) и при выборе (radio); сериализация перед `onSubmit`
  - Управление `loading`/`success` на уровне поля по результатам серверной проверки

- Валидатор: `src/validator/index.ts`
  - Чистые функции: `validateField`, `validateStep`, `validateAll`, `findStep`, `isValid`
  - Не содержит сайд-эффектов, подходит для unit-тестирования

- Сервис запросов: `src/services/checkfields.ts`
  - Обёртки над fetch: `checkField`, `checkStep`, `checkAll`
  - Единая точка для протокола/заголовков/кэша/логирования
  - Вызывается из хука; на клиенте всегда обращаемся к одному эндпоинту `/CheckFields`

- Серверная проверка: `src/app/CheckFields/route.ts`
  - Поддерживает `scope: "field" | "step" | "all"`
  - Алгоритм: локальная валидация → серверные валидаторы для полей без локальных ошибок → агрегированный ответ
  - Никакой полевой логики внутри — только оркестрация (использует реестр серверных валидаторов)

- Серверные валидаторы (реестр): `src/validator/server.ts`
  - Единый контракт: `(value, allValues, field) => Promise<string|null>`
  - Реестр по имени поля (`field.name` из схемы):
    - `email` → `validateEmailServer` (ZeroBounce)
    - `firstname`, `lastname` → `validatePersonNameServer`
    - `birthdate` → `validateBirthdateServer` 
    - `phone` → `validateGermanMobilePhoneServer`
    - `gender` → заглушка
  - Утилита `validateFieldsOnServer(fields, values)` — пакетная проверка набора полей

- Маски: `src/masks/*.ts`, реестр — `src/masks/index.ts`
  - Контракт маски: `{ onChange, onFocus?, onBlur?, inputMode?, maxLength?, normalize? }`
  - `normalize` применяется перед отправкой (напр., телефон → только `+` и цифры)

- Утилиты формы: `src/lib/form/index.ts`
  - `getVisibleFields`, `computeStepProgress`, `serializeValues`, `getFirstInvalidField`, `findFirstInvalidByValidation`


## Схема формы

Файл: `src/schemas/lead-form.schema.ts`

### Field
- Базовые: `id`, `name`, `type: "input" | "radio"`, `label`, `description?`, `placeholder?`
- Поведение: `required?`, `requiredMessage?`, `validate?(value, values) => string|null`
  - Локальные валидаторы живут в `src/validator/*.ts` и возвращают `string|null`
- Маски и UX: `mask?`, `autoComplete?`, `visibleIf?(values) => boolean`
- Для `radio`: `options: RadioOption[]`

### FormSchema
- `steps: FormStep[]`
- Хуки жизненного цикла:
  - `beforeNext({ step, stepIndex, values }) => Promise<string|null> | string | null`
  - `beforeSubmit({ values }) => Promise<string|null> | string | null`


## Поведение полей (триггеры проверки)

- Текстовые инпуты (input):
  - Серверная проверка только на `onBlur`, и только если значение непустое
  - При каждом изменении значения ошибка поля очищается (state error снимается сразу)
- Radio-группа (radio):
  - Серверная проверка выполняется немедленно при выборе значения (`onValueChange`)
  - На `blur` дополнительных проверок нет
- Мягкая проверка (кнопка «Далее»):
  - Если есть пустые поля — ошибки не показываются, подсвечивается синим `ring` и ставится фокус на ПЕРВОЕ пустое поле
  - Если поле непустое и не прошло локальную валидацию — его ошибка НЕ скрывается; `ring` ведёт к первому такому полю
  - `ring` снимается при изменении значения или при потере фокуса; программный фокус (после «Далее») `ring` не снимает
- Required-ошибки:
  - Пустые поля не валидируются на `blur`; ошибки `required` показываются при отправке формы (submit)
- Состояния:
  - На время запроса поле получает `loading`
  - При успехе поле получает `state="success"`; при ошибке отображается текст ошибки

Примечание: серверные валидаторы вызываются только для полей, которые прошли локальную проверку (нет локальной ошибки на момент запроса).

Формат ответа сервера:
```
{
  "res": 0 | 1,
  "data": {
    "<fieldName>": { "res": 0 | 1, "msg": string | null }
  }
}
```


## Навигация и отправка

- «Далее»: мягкая проверка шага (подсветка первого пустого/невалидного) → локальная проверка шага → `beforeNext` → серверная проверка шага (`scope=step`) → переход при успехе
- «Назад»: простой переход к предыдущему шагу
- «Отправить»: локальная проверка всех шагов → `beforeSubmit` → серверная проверка (`scope=all`, через реестр) → сериализация → `onSubmit`
- При ошибках фокусируется первое невалидное поле соответствующего шага


## Прогресс-бар

- Отображает прогресс по шагам
- Прогресс текущего шага — доля валидных видимых полей (`visibleIf` учитывается)
- Расчёт выполняет `computeStepProgress`


## Маски и сериализация

- Маска управляет вводом и отображением (`onChange`, `onFocus`, `onBlur`, `inputMode`, `maxLength`)
- `normalize` приводит значение к канону перед `onSubmit` (напр., телефон → `+` и цифры)
- Сериализация выполняется через `serializeValues` по зарегистрированным `normalize`

Специфика масок:
- Телефон (DE):
  - На `onFocus` автоматически подставляется префикс `+49 `, значение форматируется маской
  - Внутренняя логика «пустоты»: один префикс `+49 ` без цифр считается пустым значением
  - `inputMode: numeric`, `maxLength: 15`
  - `normalize`: оставляет только `+` и цифры (например, `+49 160 1234567` → `+491601234567`)


## use-lead-form (API)

Файл: `src/hooks/use-lead-form.ts`

Возвращает:
- `steps`, `currentStep`, `currentStepIndex`, `visibleFields`
- `values`, `errors`, `touched`
- `isSubmitting`, `isValidating`
- `serverOk: Record<string, boolean>` — поле прошло серверную проверку
- `fieldValidating: Record<string, boolean>` — поле сейчас проверяется сервером
- `highlighted: Record<string, boolean>` — флаги `ring` для подсветки первого проблемного поля
- `activePercent: number` — прогресс текущего шага
- `setInputRef(name)`, `setContainerRef(name)` — рефы для фокуса/скролла
- `updateValue(name, value)` — локальная смена значения, сброс ошибки поля, снятие `ring`
- `clearHighlight(name)` — снять `ring` (используется на `blur`)
- `blurValidateField(field)` — серверная проверка поля по blur
- `softValidateCurrentStep()` — мягкая проверка шага
- `goNext()`, `goPrev()` — навигация
- `submit(onSubmit)` — отправка с сериализацией


## Компонент LeadForm

Файл: `src/components/atoms/lead-form.tsx`

- Отображает UI, вызывает методы хука
- Кнопка «Далее» запускает мягкую проверку шага: без ошибок для пустых полей, с подсветкой `ring` и фокусом на первом проблемном
- В `Input`/`RadioGroupInput` пробрасываются `loading` и `state="success"` по результатам серверной проверки
- Для телефона: на `focus` автоподстановка `+49 `, затем форматирование маской
- При мягкой проверке сообщения об ошибках скрываются только у пустых полей; у непустых невалидных — ошибки остаются видимыми

Пример:
```tsx
// src/app/apply-loan/page.tsx
export default function ApplyLoanPage() {
  return (
    <div>
      <LeadForm
        onSubmit={async (values) => {
          console.log("Lead form submit:", values)
        }}
      />
    </div>
  )
}
```


## Серверный маршрут `/CheckFields`

Файл: `src/app/CheckFields/route.ts`

Поддерживаемые сценарии:
- `scope = "field"` + `fieldName` — проверка конкретного поля
- `scope = "step"` + `stepIndex` / `stepId` — проверка полей шага
- `scope = "all"` — проверка всех полей формы

Ответ:
```
{
  "res": 0 | 1,
  "data": {
    "<fieldName>": { "res": 0 | 1, "msg": "Error message" | null }
  }
}
```

`res` сверху — агрегированный статус, `data` — покомпонентные статусы полей.

Примечание: доменные правила (например, возраст 18–90 лет для `birthdate`, допустимые префиксы/длины для `phone`) реализованы в локальных валидаторах полей и не дублируются в серверном маршруте. Серверный маршрут вызывает внешние правила через реестр `validator/server.ts`.


## Расширение

Добавление поля нового типа:
1) Расширить `FieldType`, создать UI-компонент (в духе `Input`/`RadioGroupInput`)
2) Добавить ветку рендера в `LeadForm` по `type`
3) При необходимости создать маску в `src/masks/*` и зарегистрировать в `masks/index.ts`

Добавление серверных правил:
1) Реализовать серверный валидатор в соответствующем файле `src/validator/<field>.ts` (функция `validate<Field>Server`), вернуть `string|null`
2) Зарегистрировать его в `src/validator/server.ts` (реестр по имени поля)
3) Никаких изменений в `/CheckFields/route.ts`, хуке или компоненте не требуется

Тестирование:
- Unit: `validator`, `lib/form`, `use-lead-form`
- E2E: blur-валидация, переходы, подсветка success, `visibleIf`

## Переменные окружения

- ZeroBounce API Key: `ZEROBOUNCE_ACCESS_KEY`
- Серверный маршрут работает в Node.js рантайме (`export const runtime = "nodejs"`)


## Итог

Логика формы сосредоточена в хуке и валидаторе; компонент остаётся тонким. Серверный маршрут предоставляет единый интерфейс проверки.