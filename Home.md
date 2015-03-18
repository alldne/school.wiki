# Build
http://www.mono-project.com/docs/getting-started/install/linux/#debian-ubuntu-and-derivatives
### install build tools
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF

echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list

sudo apt-get update

sudo apt-get install mono-devel
# or sudo apt-get install mono-complete
```
### build project
```
# make sure dependencies installed
xbuild School.sln

# or
xbuild School.csproj
```
# Test
### install nunit
```
sudo apt-get install nunit-console
```
### run test
```
nunit-console path/to/your-target.exe
```
# Managing dependencies
**nuget** (package manager)

* http://headsigned.com/article/running-nuget-command-line-on-linux
* http://docs.nuget.org/consume/command-line-reference

### install dependencies
```
mono --runtime=v4.0 ~/.nuget/nuget.exe restore School.sln
```