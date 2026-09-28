# 选择比较轻量级的JDK版本
FROM eclipse-temurin:17-jre-alpine

# 复制项目中生成的jar到容器中
ADD target/hello-docker-java-1.0.0-jar-with-dependencies.jar hello-docker-app.jar

# ENTRYPOINT所设置的命令是一定会被执行, 注意启动的相对位置
ENV JAVA_OPTS=""
ENTRYPOINT [ "sh", "-c", "java $JAVA_OPTS -jar /hello-docker-app.jar" ]

# 声明容器使用8090, 非必须
EXPOSE 8090