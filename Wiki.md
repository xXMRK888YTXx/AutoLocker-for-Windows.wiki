# AutoLoker Wiki
## (En)
This program is designed to lock the computer in case you have moved away from it.
The program works as follows. The program runs two threads, one monitors the status of the workstation (locked or unlocked), the second monitors the position of the mouse and pressing the keyboard. If during the time specified in the settings, there were no mouse movements and keyboard clicks, then the workstation is blocked (equivalent to a combination of Win +L).

If the workstation is locked (by whom, it does not matter), mouse and keyboard tracking will pause, and when unblocked, it will automatically continue.

# Settings
The first time you run the program, there will be a configuration file “Settings.ini” in the directory with the program, you can set the following settings in it.
### VERSION
Settings with the current version, if this parameter differs from the one specified in the program, resets the program settings.
### LOGLEVEL
Setting responsible for logging level
The default value is 0
Valid values are from 0 to 2 
1. 0 – logging is not carried out
2. 1 – only errors are logged
3. 2 – errors and information about the operation of the program are logged (starting the service, locking the computer, pressing the burning keys) 
### IDLE_TIMEOUT_S
The setting that is responsible for the time after which the workstation will be locked in case of inactivity (the time from the last mouse movement or keyboard click to the computer lock). Specified in seconds.
The default value is 120 seconds
The acceptable value is from 10 seconds

### DELAY_PC_STATE_CHECK
Setting that corresponds to the interval for checking the standing of the workstation.
The default value is 2 seconds
The allowed value is from 1 to 30 seconds

### TASK_PROCESS_ENABLE
The setting responsible for whether processes will be terminated (a list of these processes are specified in the CLOSE_PROCESS setting).
The default value is false

PLEASE NOTE THAT AT THE MOMENT THE PROGRAM DOES NOT DISTINGUISH WHETHER THE LOCK WAS PERFORMED BY THE USER OR BY THE PROGRAM ITSELF, THESE PROCESSES WILL BE TERMINATED IN ANY CASE.

### CLOSE_PROCESS
A setting that specifies the programs that will be terminated when the workstation is locked.
Programs are indicated by indentation with a comma.
Example: CLOSE_PROCESS= example.exe , example2.exe , ..., example10.exe

Note that programs will terminate only if the TASK_PROCESS_ENABLE setting is true.

# HotKeys

### right swift+i+o
Suspends tracking the status of the workstation, mouse movement, keyboard clicks. Pressing again resumes accordingly.

## (Ru)
Данная программа предназначена для блокировки компьютера в случае, если отошли от него.
Программа работает следующим образом. Программа запускает два потока, один отслеживает состояние рабочей станции (заблокирована или разблокирована), второй наблюдает за положением мыши и нажатие на клавиатуру. Если в течении заданного в настройках, не было движений мыши и нажатий на клавиатуру, то рабочая станция блокируется (эквивалентно сочетанию Win+L).

Если рабочая станция заблокирована (кем, не имеет значения), отслеживание мыши и клавиатуры приостановятся, а при разблокировки будет автоматически продолжена.

# Настройки
При первом запуске в директории с программой будет файл конфигурации “Settings.ini”, в нём можно задать следующие настройки.
### VERSION
Настройки с текущей версией, при отличие этого параметра от указанного в программе сбрасывает настройки программы.
### LOGLEVEL
Настройка, отвечающая за уровень логирования
Значение по умолчанию - 0
Допустимые значения от 0 до 2 
1.	0 – логирование не ведётся
2.	1 – логируются только ошибки
3.	2 – логируются ошибки и информация о работе программы (запуск сервиса, блокировки компьютера, нажатие горящих клавиш) 
### IDLE_TIMEOUT_S
Настройка, отвевающая за время через которое рабочая станция будет заблокирована, в случае бездействия (время от последнего движения мыши или нажатия на клавиатуру до блокировки компьютера). Указывается в секундах.
Значение по умолчанию – 120 секунд
Допустимое значение – от 10 секунд

### DELAY_PC_STATE_CHECK
Настройка, отвевающая интервал проверки стояния рабочей станции.
Значение по умолчанию – 2 секунды
Допустимое значение – от 1 до 30 секунд

### TASK_PROCESS_ENABLE
Настройка отвевающая за то будет ли завершаться процессы (список этих процессов указываются в настройке CLOSE_PROCESS).
Значение по умолчанию – false
УЧТИТЕ, ЧТО НА ДАННЫЙ МОМЕНТ ПРОГРАММА НЕ РАЗЛИЧАЕТ, БЫЛА ЛИ БЛОКИРОВКА ВЫПОЛНЕНА ПОЛЬЗОВАТЕЛЕМ ИЛИ САМОЙ ПРОГРАММОЙ, УКАЗАННЫЕ ПРОЦЕССЫ БУДУТ ЗАВЕРШИНЫ В ЛЮБЫЕ СЛУЧАИ.

### CLOSE_PROCESS
Настройка в которой указываются программы, которые будут завершены при блокировки рабочей станции.
Программы указываются через отступ с запетой.

Пример: CLOSE_PROCESS= example.exe, example2.exe, …, example10.exe
Учтите что программы будут завершаться только если настройка TASK_PROCESS_ENABLE  равна true.

# Горящие клавиши

### Правый swift+i+o
Приостанавливает отслеживания состояния рабочей станции, движения мыши, нажатия на клавиатуру. Повторное нажатие возобновляет соответственно.