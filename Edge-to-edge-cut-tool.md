<sup><sub>[RUS]</sub></sup>
<br></br>
# Общая информация
- **Положение инструмента:** _Edit mode > Панель инструментов > Группа инструментов Loop cut_
 ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ ‌ <img width="180" height="126" alt="image" src="https://github.com/user-attachments/assets/62b0ac17-0d81-4c24-b021-f542a54b3eeb"/>

- **Путь к аддону:** _[tools/edge_to_edge_cut.py](https://github.com/Jenoclip/Blender-AI-tools/blob/main/tools/edge_to_edge_cut.py)_
<br></br><br></br><br>

# Описание
Дополненный аналог loop cut. Позволяет делать рез между двумя рёбрами по кратчайшему пути через выделенные грани не затрагивая не выделенную геометрию.

<img width="407" height="368" alt="image" src="https://github.com/user-attachments/assets/8537c4c0-adc9-4b58-a8a6-e03030f75689" />
<br></br><br></br><br></br>

# Стартовые настройки
<img width="539" height="40" alt="image" src="https://github.com/user-attachments/assets/b0bfffba-02a3-432a-8276-079f337551cd" />

- **``Factor A``:** положение точки старта реза, на оси ребра. Положение указывается в процентах от длинны ребра
- **``Factor B``:** положение точки конца реза, на оси ребра. Положение указывается в процентах от длинны ребра
- **``Snap to grid``:** притягивать точки старта и конца реза к пересечениям сетки и рёбер
<br></br><br></br><br></br>

# Пошаговое описание работы инструмента
- **Шаг 1:** _Выделение затрагиваемых граней (грани могут быть выделены и до начала работы инструмента)_
<img width="434" height="380" alt="image" src="https://github.com/user-attachments/assets/373441bc-e82d-40a1-a002-48a46395355b" />

- **Шаг 2:** _``[Enter]``_

- **Шаг 3:** _Выделение двух рёбер, через которое будет идти сечение_
<img width="410" height="374" alt="image" src="https://github.com/user-attachments/assets/c46496af-2198-4a3e-8897-13b83fcbbb8d" />

- **Шаг 4:** _``[Enter]``_

- **Шаг 5:** _Визуальное редактирование факторов (положения точек относительно рёбер)_
<img width="407" height="368" alt="image" src="https://github.com/user-attachments/assets/8537c4c0-adc9-4b58-a8a6-e03030f75689" />

- **Шаг 6:** _``[Enter]``_
