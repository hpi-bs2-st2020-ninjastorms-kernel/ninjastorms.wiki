Here you can find the API that can be used to write programs in user mode.

# Syscalls
Use `#include <syscall.h>` to use these syscalls.

`int32_t syscall(uint32_t number, void *data);`

Generic syscall, is used by all other syscalls.

`pid_t create_process(void *function);`

Call this to create another process. A process is described by a function, give a pointer to that function as a parameter. The new process will be automatically scheduled and will have the calling process as parent.

`void exit(int32_t result);`

Call this to exit execution of the current process. Is automatically called when the function that describes the process ends on `return result;`. The process will continue in the `TASK_DONE` state, which allows other processes to access the result.

`pid_t get_pid(void);`

Return process id of the current task. This pid is used in other syscalls to identify processes.

`pid_t get_parent_pid(void);`

Return process id of parent process.

`int32_t kill(pid_t target);`

Call this to end execution of a process by using the process id. This will also remove the leftover process from `TASK_DONE` state. Can only be successfully called by a predecessor (e.g. parent) of the target. Can not be used exit calling process.

`int32_t wait_on_pid(pid_t target);`

Call this to end execution of the current process until the process with pid target has finished. The call will then return the result of that process (written by `exit(result);`)

`void yield(void);`

Call this to end the current timeslice and call the scheduler. This does not have to be called normally, as the scheduler will automatically be called on timer interrupts but can perhaps be used to mitigate the effects of busy waiting.

`int32_t is_predecessor(pid_t child, pid_t pred);`

Will return 1 if the process with pid_t child has some predecessor (e.g. parent) with pid pred. Will return 0 when this is not the case.

`int32_t ipc_buffer_open(size_t size);`

Open the inter process communication buffer for other processes. Size parameter has no effect.

`int32_t ipc_buffer_close(void);`

Disallow communication via the inter process communication buffer.

`int32_t ipc_buffer_send(int32_t value, pid_t target);`

Send a word (32 Bit) to process with pid target. Will return 0 on success. Might return -1 as an error with errno `EBUFFERCLOSED` or `EBUFFERFULL`.

`int32_t ipc_buffer_read(void);`

Read a word from the ipc buffer. Will return -1 when the buffer is closed or empty. Otherwise will return the value. To determine if the read value of -1 is valid, check errno. On error, errno will be set to `EBUFFERCLOSED` or `EBUFFEREMPTY`.

`int32_t ipc_buffer_length(void);`

Return the length of the ipc buffer of the current buffer, that is the amount of words sent to the buffer that have not yet been read.

`int32_t print_tasks_info(void);`

Print some information on the current layout of the scheduling buffer and tasks array.

`int32_t shutdown(void);`

End execution of all processes.

# Other library functions

In `<thread.h>` you can find the following functions for mutexes:

`void lock_mutex(void *mutex);`

Acquire resource at mutex pointer. If that resource is currently locked, block execution until it is free (busy waiting).

`void unlock_mutex(void *mutex);`

Free resource at mutex pointer, allowing one other process to proceed after `lock_mutex`.