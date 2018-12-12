<pre>
<code>
interface LazyLogger.ILazyLogger {
  val logger:LazyLogger
}
</code>
</pre>
implement this interface

<pre>
<code>
class MainActivity : AppCompatActivity(),LazyLogger.ILazyLogger{

  override val logger by Logger.get("TAG")

  override fun onCreate(savedInstanceState: Bundle?){
    ...

    //you can do this
    debug("print debug log")
    info("print info log")
    warn("print warn log")
    error("print error log")

    try {
      throw Exception("Exception")
    } catch (ex:Exception){
      error(ex)
    }

  }
}
</code>
</pre>
