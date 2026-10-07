<sup><sub>[RUS]</sub></sup>
<br></br>
# Общая информация
- **Положение инструмента:** _Object mode > Панель инструментов > Низ списка_
<img width="158" height="115" alt="image" src="https://github.com/user-attachments/assets/b021b716-bf3f-4309-b0c8-65f423754b48" />

- **Путь к аддону:** _[tools/array_copy_tool.py](https://github.com/Jenoclip/Blender-AI-tools/blob/main/tools/array_copy_tool.py)_
<br></br><br></br><br>

# Описание
Аналог модификатора Array, но вместо дублирования геометрии в один объект, дублирует опр. объект в массив новых объектов

<img width="925" height="472" alt="image" src="https://github.com/user-attachments/assets/2a943f44-cc70-4269-804e-83502f9e518c" />
<br></br><br></br><br></br>

# Стартовые настройки
<img width="322" height="43" alt="image" src="https://github.com/user-attachments/assets/90aefa2b-fade-475e-bc4d-fc066620cbf8" />

- **``Snap to grid``:** Притягивать шаг смещения к сетке (сетка относительна направлению копирования!)
- **``Snap to angle``:** Притягивать шаг угла направления дублирования к опр. кратности угла
<br></br><br></br><br></br>

# Настройки redo-panel (появляются после совершения операции)
<img width="275" height="666" alt="image" src="https://github.com/user-attachments/assets/b2d2b473-0c38-4391-ae3c-1505d5e9a193" />

- **``Copies``:** Кол-во копий объекта
- **``Step X/Y/Z``:** Шаг смещения
- **``Direction X/Y/Z``:** Направление дублирования объекта (относительно origin'а исходного объекта)
- **``Snap to grid``:** Притягивать шаг смещения к сетке (сетка относительна направлению копирования!)
- **``Snap to angle``:** Притягивать шаг угла направления дублирования к опр. кратности углам
- **``Rotation step X/Y/Z``:** Шаг вращения (прокручивать каждый n-ый объект на этот шаг)
- **``Rotation pivot X/Y/Z``:** Центр вращения (относителен origin'а прокручиваемого объекта)
- **``Scale step X/Y/Z``:** Шаг масштабирования
- **``Scale pivot X/Y/Z``:** Центр масштабирования (относителен origin'а масштабируемого объекта)
<br></br><br></br><br></br>

# Пошаговая инструкция работы с инструментом
- **Шаг 1:** _Выделение объекта который нужно дублировать_
<img width="653" height="426" alt="image" src="https://github.com/user-attachments/assets/7245ea5f-6113-40e1-995a-bb1aab17e0d1" />

- **Шаг 2:** _Вращаем gizmo в направление куда нужно дублировать объект_
<img width="474" height="340" alt="image" src="https://github.com/user-attachments/assets/afb69c9a-1c5d-4fac-aa8e-e4a8939b0834" />

- **Шаг 3:** Растягиваем стрелки gizmo на 1 шаг смещения (до следующей итерации объекта)
<img width="680" height="402" alt="image" src="https://github.com/user-attachments/assets/d3bd129f-b1bb-4486-a642-110bc73b5e3f" />