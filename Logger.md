# Logger
<pre>
<code>
class MainActivity : AppCompatActivity(){

  val logger by Logger.get("TAG")

  override fun onCreate(savedInstanceState: Bundle?){
    ...

    logger.d("print debug log")
    logger.i("print info log")
    logger.w("print warn log")
    logger.e("print error log")

    try {
      throw Exception("Exception")
    } catch (ex:Exception){
      logger.e(ex)
    }

  }
}
</code>
</pre>
