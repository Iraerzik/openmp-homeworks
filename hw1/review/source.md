# Источник внешней версии (`external.c`)

**Что было взято** `nbomp.c`: OpenMP-версия учебной программы моделирования частиц (потенциал Леннард-Джонса плюс гравитация) из курса Cornell CS 5220 «Applications of Parallel Computers», весна 2010, автор David Bindel.

**Где взято**
- Файл: <https://www.cs.cornell.edu/~bindel/class/cs5220-s10/nbody/nbomp.c>
- Описание задания, к которому относится код (последовательная и OpenMP-версии `compute_forces`): <https://www.cs.cornell.edu/~bindel/class/cs5220-s10/hw2code.pdf>

**Чем отличается от нашей задачи.** Двумерная система, числа `float`, силы в массиве `[x0, y0, x1, y1, ...]`, добавлена гравитация, энергия не считается. Проверяется только схема распараллеливания функции `compute_forces`.
