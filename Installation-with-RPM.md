# Download And Install Mile Node And Mile Shell Using RPM

To get the latest Mile Node and Mile Shell versions check [GitHub repository](https://github.com/mile-core/mile-files).

## Install Mile Node

Domnload and install Mile Node:

```
$ rpm -ivh https://github.com/mile-core/mile-files/blob/master/mile-<version>.x86_64.rpm?raw=true
```
Where `<version>` is the version of Mile Node.

***Example:***

```
$ rpm -ivh https://github.com/mile-core/mile-files/blob/master/mile-0.4x-56.x86_64.rpm?raw=true
```
install Mile Node ver. 0.4x-56
<br>
<br>

Check Mile Node installations:

```
$ rpm -qi mile
```

### Other Options

Mile Node download only: 

```
$ wget -O mile-<version>.x86_64.rpm https://github.com/mile-core/mile-files/blob/master/mile-<version>.x86_64.rpm?raw=true
```

Install previously downloaded Mile Node:

```
$ rpm -ivh mile-<version>.x86_64.rpm
```

Update Mile Node (in case Mile Node was installed before):

```
$ rpm -Uvh https://github.com/mile-core/mile-files/blob/master/mile-<version>.x86_64.rpm?raw=true
```

**In this section** `<version>` **is the version of Mile Node** (e.g. ver. `0.4x-56`)

Unistall Mile Node:

```
$ rpm -e mile
```

## Install Mile Shell 

Domnload and install Mile Shell:

```
$ rpm -ivh https://github.com/mile-core/mile-files/blob/master/mileshell-<version>.x86_64.rpm?raw=true
```

Where `<version>` is the version of Mile Shell.

***Example:***

```
$ rpm -ivh https://github.com/mile-core/mile-files/blob/master/mileshell-0.4x-4.x86_64.rpm?raw=true
```
will install Mile Shell ver. 0.4x-4
<br>
<br>

Check Mile Shell installations:

```
$ rpm -qi mileshell
```

### Other Options

Mile Shell download only: 

```
$ wget -O mileshell-<version>.x86_64.rpm https://github.com/mile-core/mile-files/blob/master/mileshell-<version>.x86_64.rpm?raw=true
```

Install previously downloaded Mile Shell:

```
$ rpm -ivh mileshell-<version>.x86_64.rpm
```

Update Mile Shell (in case Mile Shell was installed before):

```
$ rpm -Uvh https://github.com/mile-core/mile-files/blob/master/mileshell-<version>.x86_64.rpm?raw=true
```
**In this section** `<version>` **is the version of Mile Shell** (e.g. ver. `0.4x-4`)

Unistall Mile Shell:

```
$ rpm -e mileshell
```
