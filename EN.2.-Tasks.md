Tasks are a to-do list linked to a specific date. Tasks can be linked to only one day, or they can be repeated periodically, in accordance with the specified parameters.

## Technical Details

Technically, the task is divided into two entities - "Task" and "Task Instance". The "task" is the text and settings of the task specified during creation. A "task instance" is a specific instance for a specific day, with an execution flag.

## Repeat modes

There are 6 repetition modes for the task in total. For all modes except "None", a value is used that adjusts this mode. A hint to its format is displayed in the value input field.

### None

Only one instance of the task will be created. The task will not be repeated. There is no additional value.

### Days

The task will be repeated every n days.

### Days of the month

The task will be repeated on the specified day of the month. If there are fewer days in the month than specified, an instance of the task will be created on the last day of the month (for example, if you specify the 31st day, then in October an instance of the task will be created for the 31st, and in November for the 30th).

### Days of the year

The task will be repeated on the specified day of the year. For February 29th in a non-leap year, an instance is created on the 28th.

### Weekday

The task will be repeated on the specified days of the week.

### Watches

The task will be repeated for n number of days, then m number of days the task will not be repeated. You can set several pairs of repetitions, for example: 4-2-3-5 (the task will be repeated for 4 days, it will not be for 2 days, the task will be repeated for 3 days, it will not be for 5 days, again). There must be an even number of numbers.

## Transfering to the next day and offset

By default, at the end of the day, the task instance is considered completed. However, if you set the "Transfer to the next day" flag, the task instance will be rescheduled to the next day (to be more precise, to the current day). If the "Offset next tasks" flag is set, then all subsequent instances of this task will also be shifted.

## Planning and optimization range

The planning range is the number of days in advance for which the application can create task instances. Make sure that the value is greater than the number of days between two instances of the task. For example, if a task is to be repeated every 90 days, the planning distance should be greater than 90.

The optimization range is the number of days after which completed task instances are deleted from the repository.

These two values are necessary so that the storage does not grow to an unaffordable size. You can set default values in the [settings](https://github.com/NeaEnot/Groundhog/wiki/EN.4.-Settings#planning-and-optimization-range).

## Search

Oddly enough, you can search for tasks on the search tab. The search is performed by the substring present in the formulation of the problem. When you select a found task, all its instances will be displayed with the date.