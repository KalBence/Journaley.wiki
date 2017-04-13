**Feladat elvégzője**: Egész csapat, együtt  
**Feladat megoldása**: Appveyor CI-nél beregisztrálás, majd a Settings->Build->Scripts menüponthoz beírtuk a `nuget restore` parancsot, ezután buildelve működött is.  

***

_Feladat elvégzése során_: Első próbálkozásra a Travis CI-t kezdtük el, de ott a Mono build nem működött, ezért váltottunk Apveyor-ra.



`[00:00:00] Build started`
`[00:00:00] git clone -q --branch=develop https://github.com/KalBence/Journaley.git C:\projects\journaley`
`[00:00:21] git checkout -qf c0b3b76742ed6bbe4af52ca36ba75e38811391a9`
`[00:00:21] nuget restore`
`[00:00:23] MSBuild auto-detection: using msbuild version '14.0' from 'C:\Program Files (x86)\MSBuild\14.0\bin'.`
`[00:00:24] Restoring NuGet package DeltaCompressionDotNet.1.0.0.`
`[00:00:24] Restoring NuGet package MarkdownDeep.NET.1.5.0.`
`[00:00:24] Restoring NuGet package Splat.1.6.2.`
`[00:00:24] Restoring NuGet package squirrel.windows.0.99.2.`
`[00:00:24] Restoring NuGet package StyleCop.MSBuild.4.7.48.2.`
`[00:00:24] Restoring NuGet package winapicp.1.1.0.`
`[00:00:24]   GET https://www.nuget.org/api/v2/Packages(Id='DeltaCompressionDotNet',Version='1.0.0')`
`[00:00:24]   GET https://www.nuget.org/api/v2/Packages(Id='Splat',Version='1.6.2')`
`[00:00:24]   GET https://www.nuget.org/api/v2/Packages(Id='MarkdownDeep.NET',Version='1.5.0')`
`[00:00:24]   GET https://www.nuget.org/api/v2/Packages(Id='squirrel.windows',Version='0.99.2')`
`[00:00:24]   GET https://www.nuget.org/api/v2/Packages(Id='StyleCop.MSBuild',Version='4.7.48.2')`
`[00:00:24]   GET https://www.nuget.org/api/v2/Packages(Id='winapicp',Version='1.1.0')`
`[00:00:24]   OK https://www.nuget.org/api/v2/Packages(Id='MarkdownDeep.NET',Version='1.5.0') 91ms`
`[00:00:24]   GET https://www.nuget.org/api/v2/package/MarkdownDeep.NET/1.5`
`[00:00:24]   OK https://www.nuget.org/api/v2/Packages(Id='DeltaCompressionDotNet',Version='1.0.0') 179ms`
`[00:00:24]   GET https://www.nuget.org/api/v2/package/DeltaCompressionDotNet/1.0.0`
`[00:00:24]   OK https://www.nuget.org/api/v2/Packages(Id='squirrel.windows',Version='0.99.2') 178ms`
`[00:00:24]   GET https://www.nuget.org/api/v2/package/squirrel.windows/0.99.2`
`[00:00:24]   OK https://www.nuget.org/api/v2/Packages(Id='winapicp',Version='1.1.0') 182ms`
`[00:00:24]   GET https://www.nuget.org/api/v2/package/winapicp/1.1`
`[00:00:24]   OK https://www.nuget.org/api/v2/Packages(Id='StyleCop.MSBuild',Version='4.7.48.2') 186ms`
`[00:00:24]   GET https://www.nuget.org/api/v2/package/StyleCop.MSBuild/4.7.48.2`
`[00:00:24]   OK https://www.nuget.org/api/v2/Packages(Id='Splat',Version='1.6.2') 196ms`
`[00:00:24]   GET https://www.nuget.org/api/v2/package/Splat/1.6.2`
`[00:00:24]   OK https://www.nuget.org/api/v2/package/MarkdownDeep.NET/1.5 86ms`
`[00:00:24] Installing MarkdownDeep.NET 1.5.`
`[00:00:24]   OK https://www.nuget.org/api/v2/package/Splat/1.6.2 42ms`
`[00:00:24] Installing Splat 1.6.2.`
`[00:00:25]   OK https://www.nuget.org/api/v2/package/winapicp/1.1 263ms`
`[00:00:25] Installing winapicp 1.1.`
`[00:00:25]   OK https://www.nuget.org/api/v2/package/squirrel.windows/0.99.2 275ms`
`[00:00:25] Installing squirrel.windows 0.99.2.`
`[00:00:25]   OK https://www.nuget.org/api/v2/package/StyleCop.MSBuild/4.7.48.2 272ms`
`[00:00:25] Installing StyleCop.MSBuild 4.7.48.2.`
`[00:00:25]   OK https://www.nuget.org/api/v2/package/DeltaCompressionDotNet/1.0.0 778ms`
`[00:00:25] Installing DeltaCompressionDotNet 1.0.0.`
`[00:00:25] Adding package 'MarkdownDeep.NET.1.5.0' to folder 'C:\projects\journaley\packages'`
`[00:00:25] Added package 'MarkdownDeep.NET.1.5.0' to folder 'C:\projects\journaley\packages'`
`[00:00:25] Adding package 'DeltaCompressionDotNet.1.0.0' to folder 'C:\projects\journaley\packages'`
`[00:00:25] Added package 'DeltaCompressionDotNet.1.0.0' to folder 'C:\projects\journaley\packages'`
`[00:00:25] Adding package 'winapicp.1.1.0' to folder 'C:\projects\journaley\packages'`
`[00:00:25] Added package 'winapicp.1.1.0' to folder 'C:\projects\journaley\packages'`
`[00:00:25] Adding package 'Splat.1.6.2' to folder 'C:\projects\journaley\packages'`
`[00:00:25] Added package 'Splat.1.6.2' to folder 'C:\projects\journaley\packages'`
`[00:00:26] Adding package 'squirrel.windows.0.99.2' to folder 'C:\projects\journaley\packages'`
`[00:00:26] Added package 'squirrel.windows.0.99.2' to folder 'C:\projects\journaley\packages'`
`[00:00:26] Adding package 'StyleCop.MSBuild.4.7.48.2' to folder 'C:\projects\journaley\packages'`
`[00:00:26] Added package 'StyleCop.MSBuild.4.7.48.2' to folder 'C:\projects\journaley\packages'`
`[00:00:26] `
`[00:00:26] NuGet Config files used:`
`[00:00:26]     C:\Users\appveyor\AppData\Roaming\NuGet\NuGet.Config`
`[00:00:26]     C:\ProgramData\nuget\Config\Microsoft.VisualStudio.Offline.config`
`[00:00:26]     C:\ProgramData\nuget\Config\ServiceFabricSDK.config`
`[00:00:26] `
`[00:00:26] Feeds used:`
`[00:00:26]     C:\Users\appveyor\.nuget\packages\`
`[00:00:26]     https://www.nuget.org/api/v2`
`[00:00:26]     C:\Program Files (x86)\Microsoft SDKs\NuGetPackages\`
`[00:00:26]     C:\Program Files\Microsoft SDKs\Service Fabric\packages\`
`[00:00:26] `
`[00:00:26] Installed:`
`[00:00:26]     6 package(s) to packages.config projects`
`[00:00:26] Discovering tests...OK`
`[00:00:26] Build success`