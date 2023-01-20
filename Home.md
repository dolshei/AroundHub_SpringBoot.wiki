Welcome to the AroundHub_SpringBoot wiki!

최초 실행시

/src/main/resources/logback-spring.xml 파일에서 Line 6 로그 디렉토리 설정을 맞게 해주어야 함. 

/src/main/resources/application.properties 파일의 설정을 읽어 들여 실행됨으로
아래와 같은 swagger 오류가 발생할 경우 파일 상단에 spring.mvc.pathmatch.matching-strategy=ant_path_matcher 추가
'''
org.springframework.context.ApplicationContextException: Failed to start bean 'documentationPluginsBootstrapper'; nested exception is java.lang.NullPointerException
'''

spring.profiles.active=local 로 설정
