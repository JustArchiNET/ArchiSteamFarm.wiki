# Yüksek performans kurulum

Bu, **[düşük bellek kullanımı yapılandırmasının](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Low-memory-setup)** tam tersidir. ASF'nin performansını (CPU hızı açısından) daha da artırmak istiyorsanız, bellek kullanımını artırma pahasına da olsa genellikle bu ipuçlarını uygulamak istersiniz.

---

ASF, genel dengeli ayarlamada zaten performansa öncelik vermeye çalışır. Bu nedenle performansı daha da artırmak için yapabileceğiniz pek bir şey yoktur; yine de seçenekleriniz tamamen tükenmiş değildir. Ancak bu seçeneklerin varsayılan olarak etkin olmadığını unutmayın. Bu, çoğu kullanım için dengeli sayılacak kadar uygun olmadıkları anlamına gelir; bu nedenle, getirdikleri bellek artışının sizin için kabul edilebilir olup olmadığına kendiniz karar vermelisiniz.

---

## Çalışma zaman ayarı (gelişmiş)

Aşağıdaki yöntemler **belirgin bellek artışına yol açar**; bu nedenle dikkatli kullanılmalıdır.

Bu ayarları uygulamanın önerilen yolu, `DOTNET_` ortam değişkenlerini kullanmaktır. Elbette `runtimeconfig.json` gibi başka yöntemler de kullanabilirsiniz; ancak bazı ayarlar bu yöntemle yapılandırılamaz. Ayrıca ASF, özel `runtimeconfig.json` dosyanızın üzerine bir sonraki güncellemede kendi dosyasını yazar. Bu nedenle, işlemi başlatmadan önce kolayca ayarlayabileceğiniz ortam değişkenlerini kullanmanızı tavsiye ederiz.

.NET çalışma zamanı, **[çöp toplayıcıda ince ayar yapma](https://docs.microsoft.com/dotnet/core/run-time-config/garbage-collector)** işlemini birçok farklı şekilde gerçekleştirmenize ve GC sürecini ihtiyaçlarınıza göre hassas biçimde ayarlamanıza olanak tanır. We've documented below properties that are especially important in our opinion.

### [`gcServer`](https://docs.microsoft.com/dotnet/core/run-time-config/garbage-collector#flavors-of-garbage-collection)

> Configures whether the application uses workstation garbage collection or server garbage collection.

You can read the exact specific of the server GC at **[fundamentals of garbage collection](https://docs.microsoft.com/dotnet/standard/garbage-collection/fundamentals)**.

ASF is using workstation garbage collection by default. This is mainly because of a good balance between memory usage and performance, which is more than enough for just a few bots, as usually a single concurrent background GC thread is fast enough to handle entire memory allocated by ASF.

However, today we have a lot of CPU cores that ASF can greatly benefit from, by having a dedicated GC thread per each CPU vCore that is available. This can greatly improve the performance during heavy ASF tasks such as parsing badge pages or the inventory, since every CPU vCore can help, as opposed to just 2 (main and GC). Server GC is recommended for machines with 3 CPU vCores and more, workstation GC is automatically forced if your machine has just 1 CPU vCore, and if you have exactly 2 then you can consider trying both (results may vary).

Server GC itself does not result in a very huge memory increase by just being active, but it has much bigger generation sizes, and therefore is far more lazy when it comes to giving memory back to OS. You may find yourself in a sweet spot where server GC increases performance significantly and you'd like to keep using it, but at the same time you can't afford that huge memory increase that comes out of using it. Luckily for you, there is a "best of both worlds" setting, by using server GC with **[`GCLatencyLevel`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Low-memory-setup#gclatencylevel)** configuration property set to `0`, which will still enable server GC, but limit generation sizes and focus more on memory. Alternatively, you might also experiment with another property, **[`GCHeapHardLimitPercent`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Low-memory-setup#gcheaphardlimitpercent)**, or even both of them at the same time.

However, if memory is not a problem for you (as GC still takes into account your available memory and tweaks itself), it's a much better idea to not change those properties at all, achieving superior performance in result.

---

You can enable selected properties by setting appropriate environment variables. For example, on Linux (shell):

```shell
export DOTNET_gcServer=1

./ArchiSteamFarm # For OS-specific build
./ArchiSteamFarm.sh # For generic build
```

Or on Windows (powershell):

```powershell
$Env:DOTNET_gcServer=1

.\ArchiSteamFarm.exe # For OS-specific build
.\ArchiSteamFarm.cmd # For generic build
```

---

## Recommended optimization

- Ensure that you're using default value of `OptimizationMode` which is `MaxPerformance`. This is by far the most important setting, as using `MinMemoryUsage` value has dramatic effects on performance.
- Sunucu GC'sini etkinleştirin. Server GC can be immediately seen as being active by significant memory increase compared to workstation GC. This will spawn a GC thread for every CPU thread your machine has in order to perform GC operations in parallel with maximum speed.
- If you can't afford memory increase due to server GC, consider tweaking **[`GCLatencyLevel`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Low-memory-setup#gclatencylevel)** and/or **[`GCHeapHardLimitPercent`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Low-memory-setup#gcheaphardlimitpercent)** to achieve "the best of both worlds". However, if your memory can afford it, then it's better to keep it at default - server GC already tweaks itself during runtime and is smart enough to use less memory when your OS will truly need it.

Applying recommendations above allows you to have superior ASF performance that should be blazing fast even with hundreds or thousands of enabled bots. CPU should not be a bottleneck anymore, as ASF is able to use your entire CPU power when needed, cutting required time to bare minimum. The next step would be CPU and RAM upgrades, or splitting workload across several servers and ASF instances.