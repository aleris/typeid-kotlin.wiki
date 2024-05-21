## Using with Spring Data

To enable conversion from/to TypeId created identities create converters and use with an UUID database type.

1. Reading converter:

```kotlin
import earth.adi.typeid.Id
import earth.adi.typeid.TypeId
import org.springframework.core.convert.TypeDescriptor
import org.springframework.core.convert.converter.GenericConverter
import org.springframework.data.convert.ReadingConverter

@ReadingConverter
class IdReadingConverter : GenericConverter {
  override fun getConvertibleTypes(): MutableSet<GenericConverter.ConvertiblePair> {
    return mutableSetOf(GenericConverter.ConvertiblePair(UUID::class.java, Id::class.java))
  }

  override fun convert(source: Any?, sourceType: TypeDescriptor, targetType: TypeDescriptor): Any {
    val entityType = targetType.resolvableType.resolveGenerics()[0]
    if (targetType.type == Id::class.java) {
      return TypeId.of(entityType, source as UUID)
    } else {
      throw IllegalArgumentException("Unsupported targetType: $targetType")
    }
  }
}
```

2. Writing converter:

```kotlin
import earth.adi.typeid.Id
import java.util.UUID
import org.springframework.core.convert.converter.Converter
import org.springframework.data.convert.WritingConverter

@WritingConverter
class IdWritingConverter : Converter<Id<*>, UUID> {
  override fun convert(source: Id<*>): UUID {
    return source.uuid
  }
}
```

Register the converters:

```kotlin

import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration
import org.springframework.data.jdbc.repository.config.AbstractJdbcConfiguration

@Configuration
class DataModuleConfiguration : AbstractJdbcConfiguration() {

  override fun userConverters(): List<*> {
    return listOf(
        IdReadingConverter(),
        IdWritingConverter(),
    )
  }
}

```

## Using with Spring MVC for REST services

To enable typed parameters on the rest controller interfaces,
create a formatters configurer and add it to the registry:

```kotlin
import earth.adi.typeid.Id
import earth.adi.typeid.TypeId
import java.util.*
import org.springframework.core.convert.TypeDescriptor
import org.springframework.core.convert.converter.GenericConverter
import org.springframework.format.FormatterRegistry
import org.springframework.stereotype.Component
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer

@Component
class FormattersConfigurer : WebMvcConfigurer {
  override fun addFormatters(registry: FormatterRegistry) {
    registry.addConverter(IdConverter())
  }

  class IdConverter : GenericConverter {
    override fun getConvertibleTypes(): MutableSet<GenericConverter.ConvertiblePair> {
      return mutableSetOf(GenericConverter.ConvertiblePair(String::class.java, Id::class.java))
    }

    override fun convert(
        source: Any?,
        sourceType: TypeDescriptor,
        targetType: TypeDescriptor
    ): Any {
      val entityType = targetType.resolvableType.resolveGenerics()[0]
      if (targetType.type == Id::class.java) {
        return TypeId.parse(entityType, source as String)
      } else {
        throw IllegalArgumentException("Unsupported targetType: $targetType")
      }
    }
  }
}

```
