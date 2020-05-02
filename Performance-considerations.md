Benchmarking results indicate that `Capnp.Net.Runtime` provides reasonable performance. The .NET Standard 2.1 variant shows superior performance compared to the .NET Standard 2.0 variant, thanks to exploiting the Span-based APIs. If you like to run your own experiments, the two VS solutions in the [Benchmarking folder](https://github.com/c80k/capnproto-dotnetcore/tree/master/Benchmarking) may serve as a good starting point:
* `CapnpBench.sln` contains BenchmarkDotNet-based benchmarks, with gRPC reference measurements (as it turns out, capnproto-dotnetcore is the winner).
* `CapnpProfile.sln` contains a simple setup for performance profiling with Visual Studio's built-in features. E.g. it answers the question how much time is spent in which method.

