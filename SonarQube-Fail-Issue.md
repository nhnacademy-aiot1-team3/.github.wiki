### 문제 - build하고 배포하면 SonarQube에 코드 커버리지가 0%로 뜸

### 해결책 - jacoco를 추가하기

**pom.xml에 추가**

- properties 쪽

```xml
		<sonar.java.coveragePlugin>jacoco</sonar.java.coveragePlugin>
		<sonar.dynamicAnalysis>reuseReports</sonar.dynamicAnalysis>
		<sonar.jacoco.reportPath>${project.basedir}/../target/jacoco.exec</sonar.jacoco.reportPath>
```

- build에 plugins에

```xml
                           <plugin>
				<groupId>org.jacoco</groupId>
				<artifactId>jacoco-maven-plugin</artifactId>
				<version>${jacoco.version}</version>
				<executions>
					<execution>
						<id>jacoco-initialize</id>
						<goals>
							<goal>prepare-agent</goal>
						</goals>
					</execution>
					<execution>
						<id>jacoco-site</id>
						<phase>package</phase>
						<goals>
							<goal>report</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
```


![Image](https://github.com/nhnacademy-aiot1-team3/trouble-issue/assets/55538952/ca479c91-b89d-4ed2-bf54-b4b0902755d2)



![Image](https://github.com/nhnacademy-aiot1-team3/trouble-issue/assets/55538952/08fd45c0-31ab-4b8e-b98e-7aa6b96a712b)


