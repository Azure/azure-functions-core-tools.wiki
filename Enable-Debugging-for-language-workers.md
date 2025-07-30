## dotnet

Refer to the instructions outlined in the [official docs](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide?tabs=hostbuilder%2Cwindows#debugging).

## node
```bash
# Where 5858 is the node inspect port you want to pass to the node worker
func start --language-worker -- "--inspect=5858"
```

## Java

```bash
# Where 5005 is the java debug port. 
func host start \
  --language-worker -- "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005"
```

## Python

```bash
# Where 9091 is the python debug port you can attach to. 
func host start \
  --language-worker -- "-m ptvsd --host 127.0.0.1 --port 9091"
```