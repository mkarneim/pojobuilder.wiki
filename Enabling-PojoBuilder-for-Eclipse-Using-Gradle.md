This script improves the output of the Gradle 'eclipse' plugin.

It automatically adds the PojoBuilder code generator to the "Java Compiler / Annotation Processing / Factory Path" tree node.

```groovy
apply plugin: 'java'
apply plugin: 'eclipse'

ext { aptDir='.apt_generated' }

repositories {
    mavenCentral()
    maven {
	    url "https://oss.sonatype.org/content/repositories/releases"
    }
}

configurations {
    codeGeneration
}

dependencies {
    codeGeneration 'net.karneim:pojobuilder:3.0.0'
    compile group: 'net.karneim', name: 'pojobuilder', version: '3.0.0', 
      classifier: 'annotations'
    testCompile 'org.assertj:assertj-core:1.6.1'
    testCompile 'org.hamcrest:hamcrest-core:1.3'
    testCompile 'junit:junit:4.11'
}
compileJava.classpath += configurations.codeGeneration

eclipse {
  jdt.file.withProperties { 
    it['org.eclipse.jdt.core.compiler.processAnnotations'] = 'enabled'
  }
}

eclipseJdt {
  def clos = []
  def fp = file('.factorypath')
  outputs.file fp
  clos += {
    fp.withWriter {
      new groovy.xml.MarkupBuilder(it).factorypath() {
      	configurations.codeGeneration.each {
          factorypathentry(kind:'EXTJAR', 
                           id:it, 
                           enabled:true, 
                           runInBatchMode:false)
        }
      }
    }
  }
  def prefs = { name, contents ->
    def f = file(".settings/$name")
    clos += {
      f.text = contents.stripMargin()
    }
    outputs.file f
  }
  prefs 'org.eclipse.jdt.apt.core.prefs', """\
     |eclipse.preferences.version=1
     |org.eclipse.jdt.apt.aptEnabled=true
     |org.eclipse.jdt.apt.genSrcDir=${aptDir}
     |org.eclipse.jdt.apt.processorOptions/
     |org.eclipse.jdt.apt.reconcileEnabled=true
     |"""
  doLast { clos*.run() }
}
```

Just invoke it with ```gradle cleanEclipse eclipse```.
