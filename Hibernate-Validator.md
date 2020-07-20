## Hibernate Validator

### 사용 법
 1. pom.xml에 hibernate.validator (라이브러리 다운)
 2. Controller의 인자에 해당 모델에 @Valid Annotation 추가 결과를 받을 BindingResult 추가 <br />
   ex) (@Valid Product product, BindingResult result)
 3. Controller에서 result에 error가 있는지 체크함
 4. 검증 될 해당 모델에 조건에 따른 Annotation 추가 <br />
   ex) @NotEmpty(message="The product name must not be null")
 5. view page에서 error를 리턴 했을 경우를 추가 <br />
   ex) <sf:errors path="price" cssStyle="color:red" /> 