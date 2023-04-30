Signal System is one of the most important classes in the ualib library (in the utils module), which is responsible for information transfer between objects in the entire module.

```python
# Instantiate, the parameters can be used to limit the types of arguments passed in during emit
signal = Signal(*args_types, **kwargs_types)
# Connect a function, multiple connections can be made
signal.connect(slot: Callable)
# Disconnect a function
signal.disconnect(slot: Callable)
# Send a signal, essentially calling all previously connected functions
signal.emit(*args, **kwargs)
```

# How to use Signal

```python
def foo():
    print("signal is emitted")

# 1 First, create a signal object
so = Signal()

# 2 Connect any function to the signal
so.connect(foo)

# 3 emit the signal at any time
so.emit()

# 4 All functions connected to the signal will be executed when the signal is emited
>>> "signal is emitted"
```


A signal can be one-to-one or one-to-many, and the execution order is determined by the connection order.

```python
def foo():
    print("signal is emitted")
	
def foo2():
    print("signal is emitted 2")

so = Signal()
so.connect(foo)
so.connect(foo2)
so.emit()

>>> "signal is emitted"
>>> "signal is emitted 2"
```
Signals can also send parameters, but the parameters must be defined in the connected function.

```python

def foo(x):
    print(f"signal is emitted: {x}")

so = Signal()
so.connect(foo)
so.emit("anything")  

>>> "signal is emitted: anything"
```
```python

def foo(x, y):
    print(f"signal is emitted: {x}, {y}")

so = Signal()
so.connect(foo)
so.emit("anything", "anything2")  

>>> "signal is emitted: anything, anything2"
```

Signals can also emit signals.
```python

def foo(x):
	print(f"signal is emited:{x}")

so = Signal()
so2 = Signal()
so.connect(so2.emit)
so2.connect(foo)
so.emit("anything")  

# so -> so2 -> foo
>>> "signal is emited: anything"
```

