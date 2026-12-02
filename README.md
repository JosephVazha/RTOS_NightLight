# RTOS Nightlight

An STM32F446RE-based automatic nightlight that measures ambient light with a photoresistor, and as the environment becomes darker, turns the LEDs on sequentially and smoothly increases their brightness. An RTOS is used to separate the calculations for the LED PWMs and the photoresistor polling, to allow building upon this system.

Demo: [Link](https://youtube.com/shorts/M7nPI12XdIc)

---

## Project Choice

The original project uses a photoresistor to control the brightness 3 LEDs. The ADC reads the photoresistor, and the measured value is used to calculate the PWM duty cycles for the RGB LED.

The original implementation used an ADC interrupt to read the sensor, calculate the brightness, and update the LED. This worked, but it meant that all of the processing happened inside the interrupt callback. As the project grows or potentially gets integrated into a larger system, adding more features could make the interrupt handler more complicated and harder to manage.

FreeRTOS provides a way to separate these operations into independent tasks. For example, sensor acquisition and LED control can run as separate tasks, with FreeRTOS managing when each task gets processor time. This also makes it easier to add other features in the future, such as additional sensors, communication with another device, or more complex LED behavior. 
For instance, if one were to do extensive continuous computations in an attempt to filter out the alight from the LEDs on the STM32 or the 3 RGB LEDs, that calculation doesn't necessarily need to happen immediately after the sensor reading, so this allows the microcontroller to potentially prioritize other more time critical tasks that may arise when building upon this project, like actually sending sending updated PWM output or reading new ADC values

Although this project does not strictly require an RTOS to function, using one provides a useful way to organize the software and manage multiple operations.

## Architecture Diagram
<img width="366" height="720" alt="image" src="https://github.com/user-attachments/assets/bcfaff89-ce05-4629-a36d-7983e5d6c91b" />

## Design Decisions

The project is divided into two tasks: an ADC task and an RGB task.

ADC Task: This task is responsible for acquiring live data from the photoresistor. TIM2 triggers an ADC conversion every 10 ms, giving a sampling rate of 100 Hz. Once a conversion is complete, the task reads the ADC value and sends it to the RGB task through a FreeRTOS queue.

RGB Task: This task receives ADC readings from the queue, calculates the appropriate RGB brightness values, and updates the PWM duty cycles for the LED. Keeping this processing separate from sensor acquisition makes each task responsible for one main part of the system.

The ADC task is given a higher priority than the RGB task because acquiring new sensor data is time-sensitive. The RGB task can run after the ADC task has sent its reading. This allows the system to prioritize collecting new data while still processing it promptly.

A FreeRTOS queue is used for communication between the tasks. The queue transfers ADC readings from the ADC task to the RGB task and handles access to the shared data safely. This avoids needing a separate mutex for transferring these readings.

The hardware timers are still used for their original purposes. TIM2 controls the ADC sampling rate, while TIM3 generates the PWM signals for the RGB LED. This keeps precise timing handled by the microcontroller peripherals rather than relying on software delays.

## Consequences of Using an RTOS

One major change is that sensor acquisition and LED processing no longer need to happen in the same interrupt callback. Instead, the ADC task collects sensor data and the RGB task processes it separately. This keeps the interrupt handler simple and makes it easier to add more functionality without putting additional work into an interrupt.

The RTOS also introduces some additional complexity. The project now requires task creation, priority settings, queue management, and stack allocation. There is also some scheduling overhead, and the RGB task may process a reading slightly later than it would in the original implementation.

Each task has its own stack, which stores local variables and function call information while it executes. We allocated 256 words (1 KB) of stack memory yo both tasks. This adds to the system's RAM usage and requires choosing stack sizes large enough to prevent overflow without wasting memory.

The queue introduces another consideration: if the RGB task cannot keep up with the ADC task, readings may build up or the queue may become full, which could become an issue as this project is expanded upon and more tasks, some with higher priority than RGB are added. The queue length and behavior when it fills therefore need to be considered.Since we only used the most recent photoresistor value, our queue has a length of 1, so new readings replace older unread readings rather than building up in the queue. This is appropriate for this application because the LED only needs the most recent sensor measurement. If the system were expanded to require processing on multiple samples for some fancy signal processing, a different queue configuration could be useful.

Additionally, tasks should avoid unnecessarily occupying the processor when they have no work to do. In this implementation, the RGB task blocks while waiting for new data from the queue, allowing other tasks to execute in the meantime. The ADC task, however, uses HAL_ADC_PollForConversion() to wait for the hardware-triggered conversion to complete. This function repeatedly checks the ADC status rather than blocking the task, meaning the ADC task continues to occupy the processor while polling. Since it has a higher priority than the RGB task, it can prevent the RGB task from running during this time. Although this approach is sufficient for the current application, the ADC task's polling behavior could limit processor availability as the system grows. Using ADC interrupts or DMA could improve processor utilization by allowing the ADC task to wait for a conversion to complete without continuously polling. This would become more important if additional tasks with real-time requirements were introduced.

Overall, FreeRTOS makes the project easier to expand and organize, but it also adds software complexity. For this project, the main benefit is not improved LED performance. It is the ability to separate sensor acquisition from data processing and manage additional features as the system grows.
