**Диаграмма последовательности для улучшения вакансии с помощью YandexGPT**

Сценарий:
1. Работодатель просматривает карточки вакансий и нажимает на нужную карточку для детального просмотра и редактирования.  
2. Система открывает выбранную вакансию в режиме редактирования. 
3. Работодатель нажимает кнопку “Доработать с помощью ИИ” (смотри экранные формы п.5.2.1).
4. Система проверяет заполнение обязательных полей вакансии.
5. Система создает файл запроса, используя данные вакансии в формате JSON.
6. Система отправляет файл запроса для выполнения в Yandex GPT через SDK.
7. Система получает доработанные данные от нейросети в формате JSON (так прописано в промте запроса) и заполняет в резюме такие поля как Описание вакансии, Требования, Обязанности, Условия доработанными данными.
8. Система списывает токены со счета пользователя в количестве, затраченном на запрос + ответ.
9. Пользователь просматривает поля Описание вакансии, Требования, Обязанности, Условия, при необходимости корректирует данные в этих полях и нажимает кнопку “Принять доработку” (смотри экранные формы п.5.3).
10. Система сохраняет данные новой вакансии в БД и переводит работодателя на экран с карточками вакансий

<img width="1334" height="3241" alt="Диаграмма последовательности полная версия" src="https://github.com/user-attachments/assets/b1152d0e-d649-434a-8173-f8fcdaffc0c9" />

https://www.plantuml.com/

**Исходный код**

````
@startuml
!theme plain
skinparam responseMessageBelowArrow true
skinparam sequence {
  ArrowColor #0077CC
  LifeLineBorderColor #003366
  LifeLineBackgroundColor #F0F8FF
  ParticipantBorderColor #003366
  ParticipantBackgroundColor #E6F0FF
  ParticipantFontName Arial
  ActorBorderColor #003366
  ActorBackgroundColor #FFEBCD
  ActorFontStyle bold
  BackgroundColor<<Успех>> #E8F5E9
  BackgroundColor<<Ошибка>> #FFEBEE
  BackgroundColor<<Повтор>> #FFF8E1
  BackgroundColor<<Валидация>> #E1F5FE
  BackgroundColor<<Оплата>> #F3E5F5
}

title Сценарий доработки вакансии с помощью YandexGPT (редактирование)
actor Работодатель
participant Фронтенд
participant "Бэкенд А-Работа" as Backend
database "БД А-Работы" as DB
actor "YandexGPT" as GPT

' === ОСНОВНОЙ ПОТОК ===
activate Работодатель #FFEBCD

group #E8F5E9 "1. Просмотр и выбор вакансии"
  Работодатель -> Фронтенд: Просмотр карточек вакансий
  Работодатель -> Фронтенд: Нажатие на карточку вакансии
  Фронтенд -> Backend: GET /api/vacancies/{id}
  activate Backend #E6F0FF
  Backend -> DB: SELECT * FROM vacancies WHERE id = {id}
  activate DB #F0F8FF
  DB --> Backend: 200 OK (данные вакансии)
  deactivate DB
  Backend --> Фронтенд: 200 OK
  deactivate Backend
  Фронтенд --> Работодатель: Открытие в режиме редактирования
end

group #E8F5E9 "2. Инициация доработки ИИ"
  Работодатель -> Фронтенд: Нажатие "Доработать с помощью ИИ"
  Фронтенд -> Backend: POST /api/vacancies/{id}/ai-enhance
  activate Backend #E6F0FF
  
  group #E1F5FE "4. Проверка обязательных полей"
    Backend -> Backend: Валидация обязательных полей
    alt Не заполнены обязательные поля [4а] #FFEBEE
      Backend --> Фронтенд: <color:#D32F2F>400 Bad Request: {missing_fields}
      Фронтенд -> Фронтенд: Блокировка кнопки ИИ
      Фронтенд --> Работодатель: <color:#D32F2F>Подсветка пустых полей
      Работодатель -> Фронтенд: Заполнение необходимых полей
      Фронтенд -> Backend: PATCH /api/vacancies/{id}
      Backend -> DB: UPDATE vacancy
      activate DB #F0F8FF
      DB --> Backend: 200 OK
      deactivate DB
      Backend --> Фронтенд: 200 OK
      deactivate Backend
      Фронтенд --> Работодатель: Обновление формы
      return к шагу 2 (режим редактирования)
    else Все поля заполнены
      note right: Кнопка ИИ активна
    end
  end
end

group #E8F5E9 "5-7. Обработка YandexGPT"
  Backend -> Backend: 5. Формирование JSON-запроса
  Backend -> GPT: 6. Отправка запроса (SDK) \n{vacancy_json}
  activate GPT #FFEBCD
  
  group #FFF8E1 "7. Обработка с таймаутами [7а]"
    loop 3 попытки
      GPT -> GPT: Обработка запроса
      alt Успешный ответ <5s
        GPT --> Backend: <color:#0077CC>200 OK \n{enhanced_json}
        break
      else Таймаут >5s
        GPT --> Backend: <color:#D32F2F>504 Gateway Timeout
        Backend -> Backend: Повторить попытку?
        alt < 3 попыток
          note right #FFF8E1: Повтор #%loopcount%
        else Превышено кол-во попыток
          Backend --> Фронтенд: <color:#D32F2F>504 Timeout
          Фронтенд --> Работодатель: <color:#D32F2F>"Превышено время ожидания"
          deactivate GPT
          deactivate Backend
          return к шагу 1 (список вакансий)
        end
      end
    end
  end
  deactivate GPT
  
  Backend -> Backend: 7. Заполнение полей:\n- Описание вакансии\n- Требования\n- Обязанности\n- Условия
end

group #F3E5F5 "8. Списание токенов"
  Backend -> Backend: Расчет стоимости запроса
  Backend -> DB: UPDATE users \nSET tokens = tokens - {cost} \nWHERE id = {user_id}
  activate DB #F0F8FF
  DB --> Backend: 200 OK
  deactivate DB
end

Backend --> Фронтенд: 200 OK (доработанная вакансия)
deactivate Backend
Фронтенд --> Работодатель: Отображение доработанных полей:\n- Описание\n- Требования\n- Обязанности\n- Условия

group #E8F5E9 "9. Подтверждение доработки"
  Работодатель -> Фронтенд: Просмотр и корректировка полей
  alt Нажатие "Отклонить доработку" [9а]
    Фронтенд -> Фронтенд: Удаление временных данных ИИ
    Фронтенд --> Работодатель: Возврат к исходным данным
    return к шагу 2 (режим редактирования)
  end
  
  alt Нажатие "Не сохранять" [12а]
    Фронтенд -> Работодатель: Показать подтверждение отмены
    alt Подтверждение отмены ("Не сохранять")
      Фронтенд -> Фронтенд: Отмена изменений
      Фронтенд --> Работодатель: Закрытие формы
      return к шагу 1 (список вакансий)
    else Отмена подтверждения
      Фронтенд --> Работодатель: Продолжение редактирования
      return к шагу 2 (режим редактирования)
    end
  end
  
  Работодатель -> Фронтенд: Нажатие "Принять доработку"
end

group #E8F5E9 "10. Сохранение вакансии"
  Фронтенд -> Backend: PUT /api/vacancies/{id} \n{updated_data}
  activate Backend #E6F0FF
  Backend -> DB: UPDATE vacancy
  activate DB #F0F8FF
  alt Ошибка сохранения [10а] #FFEBEE
    DB --> Backend: <color:#D32F2F>500 Internal Server Error
    deactivate DB
    Backend --> Фронтенд: <color:#D32F2F>500 Database Error
    Фронтенд -> Фронтенд: Обновление списка вакансий
    Фронтенд --> Работодатель: <color:#D32F2F>"Ошибка записи данных"
  else Успешное сохранение
    DB --> Backend: 200 OK
    deactivate DB
    Backend --> Фронтенд: 200 OK
    Фронтенд -> Фронтенд: Обновление списка вакансий
    Фронтенд --> Работодатель: Перенаправление в список вакансий
  end
  deactivate Backend
end

deactivate Фронтенд
deactivate Работодатель
@enduml
````

