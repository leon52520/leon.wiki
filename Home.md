`<c:forEach items="${list }" var="ele" varStatus="vs">
		<c:choose>
			<c:when test="${vs.first }"><hr>index:${vs.index}count:${vs.count }:第一个:${ele }<br></c:when>
			<c:when test="${vs.last }">index:${vs.index}count:${vs.count }:最后一个:${ele }<hr></c:when>
			<c:otherwise>index:${vs.index}count:${vs.count }:第${vs.current }个:${ele }<br></c:otherwise>
		</c:choose>
		
	</c:forEach>`