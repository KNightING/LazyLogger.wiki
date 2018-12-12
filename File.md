# File
<pre>
<code>
class MainActivity : AppCompatActivity(){

  val logger by Logger.get("TAG")

  override fun onCreate(savedInstanceState: Bundle?){
    ...

    LazyLoggerManager.registerFile(
      
      //will write level debug,info,warn,error log
      LazyLogFile("logName1","fileFullPath1"),

      //will write level ,info,warn,error log
      LazyLogFile("logName2","fileFullPath2",LazyLog.Level.INFO,LazyLog.Level.ERROR), 
    )

    logger.d("write log to file")
    //will write to file logName1
    
    logger.i("write log to file")
    //will write to file logName1 and logName2

  }
}
</code>
</pre>
