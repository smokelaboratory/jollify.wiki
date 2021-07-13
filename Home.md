# Jollify

Jollify is an android library which leverages Kotlin DSL to simplify view animations

## Topics
* [Features](#features)
* [Installation](#Installation)
* [Usage](#Usage)

## Features
* Written in Kotlin DSL
* Reduces animation boilerplate code
* Supports all basic animations
* Supports simultaneous animations 
* Supports sequential animations 

## Installation

### Gradle Dependency

* Add the JitPack repository to your **project level build.gradle** file.

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

* Add the library dependency in your **app level build.gradle** file.

```
dependencies {
    implementation 'com.github.smokelaboratory:jollify:1.0.0'
}
```

## Usage

### Single animations

```kotlin
view.jollify(
    rotate {
        duration = 1000
        end = 180f
        repeat = repeat {
            repeatMode = JollyRepetition.RepeatMode.REVERSE
        }
    })
```
### Simultaneous animations

```kotlin
view.jollify(
    together(
        scaleX {
            end = 1.2f
        },
        scaleY {
            end = 1.2f
        },
        fade {
            end = 1f
        })
    {
        duration = 2000
        repeat = repeat {
            repeatMode = JollyRepetition.RepeatMode.RESTART
            repeatCount = 5
        }
    })
```

### Sequential animations

```kotlin
view.jollify(
    sequence(
        rotate {
            end = 180f
        },
        translateX {
            startDelay = 1000
            end = -180f
        },
        translateX {
            begin = -180f
            end = 180f
        })
)
```

### Hybrid animations

```kotlin
view.jollify(
    sequence(
        together(
            scaleX {
                end = 1.2f
            },
            scaleY {
                end = 1.2f
            }
        )
        {
            duration = 2000
        },
        translateX {
            end = -180f
        },
        translateX {
            begin = -180f
            end = 180f
        })
)
```

### Adding listeners, interpolators, evaluators

```kotlin
view.jollify(
    rotate {
        end = 180f
        
        interpolator = AccelerateDecelerateInterpolator()
        evaluator = ArgbEvaluator()
        listener = object : Animator.AnimatorListener {
            override fun onAnimationRepeat(animation: Animator?) {}
            override fun onAnimationEnd(animation: Animator?) {}
            override fun onAnimationCancel(animation: Animator?) {}
            override fun onAnimationStart(animation: Animator?) {}
        }
    })
```

### More control
Use the returned animator object to have more control over entire animation

```kotlin
val animator = view.jollify(...)
```

## License

```
   Copyright © 2021 smokelaboratory

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```