ubuntu@ip-10-0-0-66:~/alluxio-enterprise-2.5.0-SNAPSHOT$ spark-shell
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
[ERROR] Failed to construct terminal; falling back to unsupported
java.lang.NumberFormatException: For input string: "0x100"
        at java.lang.NumberFormatException.forInputString(NumberFormatException.java:65)
        at java.lang.Integer.parseInt(Integer.java:580)
        at java.lang.Integer.valueOf(Integer.java:766)
        at scala.tools.jline_embedded.internal.InfoCmp.parseInfoCmp(InfoCmp.java:59)
        at scala.tools.jline_embedded.UnixTerminal.parseInfoCmp(UnixTerminal.java:242)
        at scala.tools.jline_embedded.UnixTerminal.<init>(UnixTerminal.java:65)
        at scala.tools.jline_embedded.UnixTerminal.<init>(UnixTerminal.java:50)
        at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
        at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
        at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
        at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
        at java.lang.Class.newInstance(Class.java:442)
        at scala.tools.jline_embedded.TerminalFactory.getFlavor(TerminalFactory.java:211)
        at scala.tools.jline_embedded.TerminalFactory.create(TerminalFactory.java:102)
        at scala.tools.jline_embedded.TerminalFactory.get(TerminalFactory.java:186)
        at scala.tools.jline_embedded.TerminalFactory.get(TerminalFactory.java:192)
        at scala.tools.jline_embedded.console.ConsoleReader.<init>(ConsoleReader.java:243)
        at scala.tools.jline_embedded.console.ConsoleReader.<init>(ConsoleReader.java:235)
        at scala.tools.jline_embedded.console.ConsoleReader.<init>(ConsoleReader.java:223)
        at scala.tools.nsc.interpreter.jline_embedded.JLineConsoleReader.<init>(JLineReader.scala:64)
        at scala.tools.nsc.interpreter.jline_embedded.InteractiveReader.<init>(JLineReader.scala:33)
        at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
        at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
        at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
        at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
        at scala.tools.nsc.interpreter.ILoop$$anonfun$scala$tools$nsc$interpreter$ILoop$$instantiater$1$1.apply(ILoop.scala:858)
        at scala.tools.nsc.interpreter.ILoop$$anonfun$scala$tools$nsc$interpreter$ILoop$$instantiater$1$1.apply(ILoop.scala:855)
        at scala.tools.nsc.interpreter.ILoop.scala$tools$nsc$interpreter$ILoop$$mkReader$1(ILoop.scala:862)
        at scala.tools.nsc.interpreter.ILoop$$anonfun$22$$anonfun$apply$10.apply(ILoop.scala:873)
        at scala.tools.nsc.interpreter.ILoop$$anonfun$22$$anonfun$apply$10.apply(ILoop.scala:873)
        at scala.util.Try$.apply(Try.scala:192)
        at scala.tools.nsc.interpreter.ILoop$$anonfun$22.apply(ILoop.scala:873)
        at scala.tools.nsc.interpreter.ILoop$$anonfun$22.apply(ILoop.scala:873)
        at scala.collection.immutable.Stream$$anonfun$map$1.apply(Stream.scala:418)
        at scala.collection.immutable.Stream$$anonfun$map$1.apply(Stream.scala:418)
        at scala.collection.immutable.Stream$Cons.tail(Stream.scala:1233)
        at scala.collection.immutable.Stream$Cons.tail(Stream.scala:1223)
        at scala.collection.immutable.Stream.collect(Stream.scala:435)
        at scala.tools.nsc.interpreter.ILoop.chooseReader(ILoop.scala:875)
        at org.apache.spark.repl.SparkILoop$$anonfun$process$1$$anonfun$newReader$1$1.apply(SparkILoop.scala:184)
        at org.apache.spark.repl.SparkILoop$$anonfun$process$1$$anonfun$newReader$1$1.apply(SparkILoop.scala:184)
        at scala.Option.fold(Option.scala:158)
        at org.apache.spark.repl.SparkILoop$$anonfun$process$1.newReader$1(SparkILoop.scala:184)
        at org.apache.spark.repl.SparkILoop$$anonfun$process$1.org$apache$spark$repl$SparkILoop$$anonfun$$preLoop$1(SparkILoop.scala:188)
        at org.apache.spark.repl.SparkILoop$$anonfun$process$1$$anonfun$startup$1$1.apply(SparkILoop.scala:249)
        at org.apache.spark.repl.SparkILoop$$anonfun$process$1$$anonfun$startup$1$1.apply(SparkILoop.scala:247)
        at org.apache.spark.repl.SparkILoop$$anonfun$process$1.withSuppressedSettings$1(SparkILoop.scala:235)
        at org.apache.spark.repl.SparkILoop$$anonfun$process$1.startup$1(SparkILoop.scala:247)
        at org.apache.spark.repl.SparkILoop$$anonfun$process$1.apply$mcZ$sp(SparkILoop.scala:282)
        at org.apache.spark.repl.SparkILoop.runClosure(SparkILoop.scala:159)
        at org.apache.spark.repl.SparkILoop.process(SparkILoop.scala:182)
        at org.apache.spark.repl.Main$.doMain(Main.scala:78)
        at org.apache.spark.repl.Main$.main(Main.scala:58)
        at org.apache.spark.repl.Main.main(Main.scala)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at org.apache.spark.deploy.JavaMainApplication.start(SparkApplication.scala:52)
        at org.apache.spark.deploy.SparkSubmit.org$apache$spark$deploy$SparkSubmit$$runMain(SparkSubmit.scala:851)
        at org.apache.spark.deploy.SparkSubmit.doRunMain$1(SparkSubmit.scala:167)
        at org.apache.spark.deploy.SparkSubmit.submit(SparkSubmit.scala:195)
        at org.apache.spark.deploy.SparkSubmit.doSubmit(SparkSubmit.scala:86)
        at org.apache.spark.deploy.SparkSubmit$$anon$2.doSubmit(SparkSubmit.scala:926)
        at org.apache.spark.deploy.SparkSubmit$.main(SparkSubmit.scala:935)
        at org.apache.spark.deploy.SparkSubmit.main(SparkSubmit.scala)
Spark context Web UI available at http://ip-10-0-0-66.us-east-2.compute.internal:4040
Spark context available as 'sc' (master = yarn, app id = application_1606736587017_0003).
Spark session available as 'spark'.
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 2.4.0-cdh6.2.1
      /_/

Using Scala version 2.11.12 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_144)
Type in expressions to have them evaluated.
Type :help for more information.
scala> val data = sc.textFile("alluxio:///testing/randomtext")
data: org.apache.spark.rdd.RDD[String] = alluxio:///testing/randomtext MapPartitionsRDD[1] at textFile at <console>:24
scala> data.collect
res0: Array[String] = Array("SEQ??org.apache.hadoop.io.Text?org.apache.hadoop.io.Text??????$`0m?���"��oo�???????10valvulotomy rechar subangulated dithery bromate �?�pelvimetry valvulotomy unanatomized intrabred subangulated pondside sarcologist intrabred nummi quintette unstipulated beneficent inventurous toxoplasmosis prepavement terrestrially symbiogenetically bladderwort stronghearted dunkadoo pony poleax Kenipsim generalizable enhedge Bassaris warlike oversand metaphonical Spencerism flippantness serphoid manganosiderite hypochondriacism rave ultraobscure brutism silicize Arneb dispermy Pishquow various toxoplasmosis ???t???65by trip prescriber Bermudian prepavement ununiformly �?;parquet minniebush transcortical biopsic unevoked monander unefficient neuromimesis phytonic rivethead ...
scala> val data2 = data.flatMap(line=>line.split(" ")).map(x=>(x,1)).reduceByKey(_+_)
data2: org.apache.spark.rdd.RDD[(String, Int)] = ShuffledRDD[4] at reduceByKey at <console>:25
scala> data2.collect
res1: Array[(String, Int)] = Array((lophotrichic,1), (sertularian,3), (lifter,3), (hackneyed,3), (anta,4), (danseuse,5), (socioromantic,1), (Jerusalem,9), (pentosuria,1), (unimmortal,5), (shallowish,7), (serosanguineous,2), (choralcelo,4), (aquiline,6), (Zanta,1), (gunshop,3), (coldfinch,3), (Kenipsim,4), (amylogenesis,1), (antivenin,2), (depravity,1), (toplike,2), (???????a`undiffusive,1), (periarthritis,2), (figured,4), (ungrave,1), (uninductive,2), (soorkee,2), (???�???DCinfrastapedial,1), (�?�ferrogoslarite,1), (perculsive,3), (Lincolnlike,3), (rivethead,3), (repealableness,4), (SEQ??org.apache.hadoop.io.Text?org.apache.hadoop.io.Text???????W?`�n��dWpRQ�+�???�???QPunrealize,1), (ethmopalatal,3), (consumptional,2), (proboscidiform,4), (???�???edFouquieria,1), (redecrease,7), (unacces...
scala> data2.saveAsTextFile("alluxio:///sparkoutput/")
20/11/30 12:11:03 WARN hadoop.AbstractFileSystem: delete failed: Path "/sparkoutput/.spark-staging-5" does not exist.