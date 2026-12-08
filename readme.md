# Spring AI prompt engineering

A Spring Boot app with several endpoints showing what Spring AI can do with OpenAI.

## Endpoints

- Chat agent with a system prompt
- Structured output: the answer is mapped directly to a Java object
- Streaming responses
- Multimodal: send a photo of an ID card and get its fields back as JSON
- Image generation

## Stack

Java, Spring Boot, Spring AI, OpenAI.

## Run it

Set your OpenAI key in `application.properties`, then:

```bash
./mvnw spring-boot:run
```
