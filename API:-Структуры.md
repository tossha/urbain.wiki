## Система отсчёта
* id (int) — ID системы отсчёта
* type (int) — тип системы отсчёта, константа
* config (object) — все данные необходимые для полного описания системы отсчёта, зависит от типа:
  * При type == INERTIAL_ECLIPTIC (1)
    * origin (int) — ID объекта в центре системы отсчёта
  * При type == INERTIAL_BODY_EQUATORIAL (2)
    * origin (int) — ID объекта в центре системы отсчёта
  * При type == INERTIAL_BODY_FIXED (3)
  * * origin (int) — ID объекта в центре системы отсчёта
  * При type == INERTIAL_TOPOCENTRIC (4)
    * origin (int) — ID объекта в центре системы отсчёта
    * lat (float) — широта
    * lon (float) — долгота
    * height (float) — высота над поверхностью
  * При type == ICRF (5)
    * нет параметров
  * При type == J2000_EQUATORIAL (6)
    * нет параметров
  * При type == J2000_ECLIPTIC (7)
    * нет параметров
  * При type == BODY_FIXED (8)
    * origin (int) — ID объекта в центре системы отсчёта
  * При type == TOPOCENTRIC (9)
    * origin (int) — ID объекта в центре системы отсчёта
    * lat (float) — широта
    * lon (float) — долгота
    * height (float) — высота над поверхностью

## Траектория

## Объект 