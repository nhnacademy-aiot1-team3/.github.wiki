# 개요

Spring Rest Docs는 rest API 를 문서화하는데 도움을 주는 도구다.

1. 테스트 코드를 실행하면 snippets라는 문서에 사용될 조각들이 생성된다.
2. 조각들을 사용자가 의도하는 대로 템플릿에 넣는다.
3. 템플릿을 기준으로 html파일을 생성한다.

# Tutorial

1. ### dependencies에 추가

```
<dependency>
    <groupId>org.springframework.restdocs</groupId>
    <artifactId>spring-restdocs-mockmvc</artifactId>
    <scope>test</scope>
</dependency>
```

2. ### build/plugins에 추가

```
<plugin>
	<groupId>org.asciidoctor</groupId>
	<artifactId>asciidoctor-maven-plugin</artifactId>
	<executions>
		<execution>
			<id>generate-docs</id>
			<phase>prepare-package</phase>
			<goals>
				<goal>process-asciidoc</goal>
			</goals>
			<configuration>
				<backend>html</backend>
				<doctype>book</doctype>
			</configuration>
		</execution>
	</executions>
	<dependencies>
		<dependency>
			<groupId>org.springframework.restdocs</groupId>
			<artifactId>spring-restdocs-asciidoctor</artifactId>
			<version>2.0.4.RELEASE</version>
		</dependency>
	</dependencies>
</plugin>
```

3. ### 테스트 코드

```java
package com.nhnacademy.security.day1.controller;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.nhnacademy.security.day1.model.MemberCreateRequest;
import com.nhnacademy.security.day1.model.MemberResponse;
import com.nhnacademy.security.day1.service.MemberService;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.restdocs.AutoConfigureRestDocs;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.restdocs.mockmvc.MockMvcRestDocumentation.document;
import static org.springframework.restdocs.operation.preprocess.Preprocessors.preprocessRequest;
import static org.springframework.restdocs.operation.preprocess.Preprocessors.prettyPrint;
import static org.springframework.restdocs.payload.PayloadDocumentation.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(MemberRestController.class)
@AutoConfigureRestDocs(outputDir = "target/snippets")
//@WithMockUser
class MemberRestControllerTest {


    @MockBean
    private MemberService testMemberService;
    private ObjectMapper objectMapper;

    @Autowired
    MockMvc mvc;

    @BeforeEach
    void setUp() {
        objectMapper = new ObjectMapper();
    }

    @Test
    @DisplayName("멤버 추가 테스트")
    void testCreateMember() throws Exception {
        MemberCreateRequest memberCreateRequest = new MemberCreateRequest("admin", "admin", "ROLE_ADMIN");

        MemberResponse memberResponse = new MemberResponse(1L, "admin");
        when(testMemberService.createMember(any(MemberCreateRequest.class))).thenReturn(memberResponse);

        mvc.perform(post("/members")
                        .content(objectMapper.writeValueAsBytes(memberCreateRequest))
                        .contentType(MediaType.APPLICATION_JSON)
                        .accept(MediaType.APPLICATION_JSON))
                .andExpect(status().isCreated())
                .andDo(print())
                .andExpect(jsonPath("$.id").value(1L))
                .andExpect(jsonPath("$.name").value("admin"))
                .andDo(document("member-create-success",
                        preprocessRequest(prettyPrint()),
                        requestFields(
                                fieldWithPath("name").description("아이디"),
                                fieldWithPath("pwd").description("비밀번호"),
                                fieldWithPath("authority").description("권한")),
                        responseFields(
                                fieldWithPath("id").description("아이디"),
                                fieldWithPath("name").description("이름")
                        )));
    }
}

```

# Output

target/snippets에 결과 확인하기

```
ifndef::snippets-url[]
:snippets: ../../../../target/snippets
endif::[]

=== 멤버(Member)

등록
include::{snippets}/member-create-success/curl-request.adoc[]
include::{snippets}/member-create-success/curl-request.adoc[]
include::{snippets}/member-create-success/response-body.adoc[]
include::{snippets}/member-create-success/http-request.adoc[]
include::{snippets}/member-create-success/http-response.adoc[]
include::{snippets}/member-create-success/httpie-request.adoc[]
include::{snippets}/member-create-success/response-body.adoc[]
include::{snippets}/member-create-success/response-fields.adoc[]
```

```
= Test
Test <양현성>
v2024.02.27
:doctype: book
:icons: font
:toc: left
:toc-title: 목차
:toclevels: 3
:sectlinks:
:sectnums:
:source-highlighter: coderay
// :source-highlighter: highlightjs

== 개요

연습용 명세서

== API
//멤버
include::{docdir}/member/member.adoc[]
```