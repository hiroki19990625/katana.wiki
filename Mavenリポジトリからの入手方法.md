Kotlinを使用する場合
```
plugins {
    id 'org.jetbrains.kotlin.jvm' version '1.3.41'
    // Fat Jarを作るライブラリ
    id 'com.github.johnrengelman.shadow' version '2.0.3'
}

group '<your group>'
version '<version>'

repositories {
    mavenCentral()

    // リポジトリ
    maven {
        url "https://hiroki19990625.github.io/maven-repo/"
    }
}

dependencies {
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk8"

    // 依存関係に登録
    implementation "jp.katana.server:katana-server:1.0-SNAPSHOT"
    // implementation "jp.katana.nbt:katana-nbt:1.0-SNAPSHOT"
    // implementation "jp.katana.math:katana-math:1.0-SNAPSHOT"
}

// メインクラスの設定
jar {
    manifest {
        attributes 'Main-Class': '<main class>'
    }
}

compileKotlin {
    kotlinOptions.jvmTarget = "1.8"
}
compileTestKotlin {
    kotlinOptions.jvmTarget = "1.8"
}

// キャッシュを無効化
configurations.all {
    resolutionStrategy {
        cacheChangingModulesFor 0, 'seconds'
    }
}
```

Javaを利用する場合
```
plugins {
    // Fat Jarを作るライブラリ
    id 'com.github.johnrengelman.shadow' version '2.0.3'
}

group '<your group>'
version '<version>'

repositories {
    mavenCentral()

    // リポジトリ
    maven {
        url "https://hiroki19990625.github.io/maven-repo/"
    }
}

dependencies {
    // 依存関係に登録
    implementation "jp.katana:katana:1.0-SNAPSHOT"
    // implementation "jp.katana.nbt:katana-nbt:1.0-SNAPSHOT"
    // implementation "jp.katana.math:katana-math:1.0-SNAPSHOT"
}

// メインクラスの設定
jar {
    manifest {
        attributes 'Main-Class': '<main class>'
    }
}

// キャッシュを無効化
configurations.all {
    resolutionStrategy {
        cacheChangingModulesFor 0, 'seconds'
    }
}
```