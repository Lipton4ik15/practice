# RobloxQuest (день 6)
Мини-сцена: две платформы, лестница из трёх ступеней, два сменяемых цветных блока.

## Запуск
Открыть место в Roblox Studio, нажать F5. Для мультиплеер-теста — F7.

## Управление
E — сменить цвет ColorBlock, Q — сменить цвет ColorBlock2.
Кулдаун: сервер отклоняет запросы чаще, чем раз в 0,5 с.

## Структура
ColorServer — ServerScriptService; ColorClient — StarterPlayerScripts;
ColorChanger и GameConfig — ModuleScript в ReplicatedStorage;
RemoteEvent-ы ChangeColor и ChangeColor2 — там же.
