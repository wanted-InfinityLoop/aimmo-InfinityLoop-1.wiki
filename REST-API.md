### REST API란

URI는 자원을 표현하고 자원에 대한 행위는 HTTP Method(GET, POST, PUT, DELETE)로 표현    
사용자 행위를 HTTP Method로 분리해 url의 구조를 단순화시킴으로써 개발의 확장과 수정을 쉽게 해줌


|Method|역할|
|-|-|
|POST|POST를 통해 해당 URI를 요청하면 리소스를 생성|
|GET|GET를 통해 해당 리소스를 조회|
|PUT|PUT를 통해 해당 리소스 수정|
|DELETE|DELETE를 통해 리소스 삭제|

### REST API 설계의 장점
장고에서 프로젝트 진행 시 views에서 하나의 템플릿에 하나의 클래스/함수가 각각 할당된다. 이는 코드 재활용성이 떨어지며 효율적이지 않다    
REST API설계시 url이 훨씬 직관적이며 간결해진다.  

실제 REST API설계로 로직을 짠 팀원과 그렇지 않은 팀원의 코드를 보면 GET과 POST 메소드만으로 API를 설계한 경우 아래의 로직을 보면 모든 기능에 대한 API를 구현한 것을 볼 수 있다. 또한 들어온 요청의 역할을 한눈에 알아보기 어렵다.

> REST API 설계한 로직   
```python
class PostingView(View):
    '''
    # 게시글 불러오기
    '''

    def get(self, request, posting_id):
        if not Posting.objects.filter(id=posting_id).exists():
            return JsonResponse(
                {"message": f"POSTING_{posting_id}_NOT_FOUND"}, status=404
            )

        posting = Posting.objects.get(id=posting_id)

        result = {
            "id": posting.id,
            "author": posting.author.name,
            "title": posting.title,
            "text": posting.text,
            "created_time": posting.created_time,
            "updated_at": posting.updated_at,
        }
        return JsonResponse({"result": result}, status=200)    
    
    '''
    # 게시글 수정
    '''
    @login_decorator
    def put(self, request, posting_id):
        try:
            if not Posting.objects.filter(id=posting_id).exists():
                return JsonResponse(
                    {"message": f"POSTING_{posting_id}_NOT_FOUND"}, status=404
                )

            posting = Posting.objects.get(id=posting_id)

            if request.user.id != posting.author_id:
                return JsonResponse({"message": "FORBIDDEN"}, status=403)

            data = json.loads(request.body)
            posting.text = data["text"]
            posting.save()

            return JsonResponse(
                {"message": f"{posting.title} has successfully updated"}, status=200
            )
        except KeyError:
            return JsonResponse({"message": "KEY_ERROR"}, status=400)


    '''
    # 게시글 삭제
    '''
    @login_decorator
    def delete(self, request, posting_id):
        try:
            if not Posting.objects.filter(id=posting_id).exists():
                return JsonResponse(
                    {"message": f"POSTING_{posting_id}_NOT_FOUND"}, status=404
                )

            posting = Posting.objects.get(id=posting_id)

            if request.user.id != posting.author_id:
                return JsonResponse({"message": "FORBIDDEN"}, status=403)

            posting.delete()

            return JsonResponse(
                {"message": f"{posting.title} has successfully deleted"}, status=204
            )
        except KeyError:
            return JsonResponse({"message": "KEY_ERROR"}, status=400)
```

> GET과 POST만으로 설계한 로직

```python
class PostCreateView(View):

    @login_check
    def post(self, request):
        data = json.loads(request.body)
        Post.objects.create(
            title = data['title'],
            content = data['content'],
            writer = User.objects.filter(id = request.user.id).first()
        )
        return JsonResponse({'message':'Success'}, status=200)


class PostListView(View):
    
    def get(self, request, *args, **kwargs):
        limit = int(request.GET.get('limit', 10))
        offset = int(request.GET.get('offset', 0))
        posts = Post.objects.values('title', 'writer__userid', 'created_at', 'id')[offset:offset + limit] 
        return JsonResponse({'count': posts.count(), 'data': list(posts)}, status=200)


class PostDetailView(View):
    
    def get(self, request, *args, **kwargs):
        try:
            post = Post.objects.get(id = kwargs['id'])
            post = {
                'author': post.writer.userid,
                'title': post.title,
                'content': post.content,
                'created_at': post.created_at,
                'updated_at': post.updated_at
            }
            return JsonResponse({'post':post}, status=200)
        except Post.DoesNotExist:
            return JsonResponse({'message':'no post'}, status=400)
```