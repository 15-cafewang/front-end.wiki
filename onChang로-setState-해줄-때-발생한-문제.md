# 글 수정 시 위치 입력값이 다른 입력값에 의해 변경되는 현상
## 문제상황
- 첫 런칭 이후, 유저 피드백을 반영하여 카페 후기 작성 항목에 **도시 선택 항목**을 추가하기로 하였습니다. 
해당 항목을 추가하기 전에는 onChange 이벤트로 입력값이 변화할 때마다, 상태값을 업데이트시켜주고 있었습니다. 이 코드를 그대로, 유지보수하려다보니 문제가 발행하였습니다.
  ```jsx
  <TextInput
    ...

    onChange={(e) => {
      setPost({ ...post, title: e.target.value });
    }}
    placeholder={boardName === "cafeBoard" ? "카페 이름" : "게시글 제목"}
    value={post ? post.title : ""}
  />
  ```

  수정시에는 `post`를 서버로 부터 받아온 값으로 상태를 업데이트해주었습니다.
  ```jsx
  useEffect(() => {
      // 수정모드인데 리덕스에 현재 게시물 정보가 남아있다.
      if (isEdit && currentPost) {
        setPost(currentPost);
        return;
      }

      // 수정모드인데 현재 게시물에 대한 정보가 없을 때 (리덕스 초기화 되었을 때)
      if (isEdit && !currentPost) {
        if (boardName === "cafeBoard") {
          getCafeDetail(params.id).then((res) => {
            setPost(res.data.data);
          });
        }
        if (boardName === "bulletinBoard") {
          getPostDetail(params.id).then((res) => {
            setPost(res.data.data);
          });
        }
      }
    }, [boardName, currentPost, isEdit, params.id]);
  ```
  위치 값은, 사용자로 부터 받을 때는 `region`, `detailLocation`을 따로 받고, 서버와는 `location`으로 통합해서 주고 받기 때문에 다음과 같이 따로 관리해주었습니다.

  ```jsx
  useEffect(() => {
    if (boardName === "cafeBoard") {
      if (isEdit && post) {
        if (!isDown && !region) setRegion(post.location.split(" ")[0]);
      }
    }
  }, [isDown, region, post, isEdit, boardName]);
  ```
  useEffect 안의 의존성배열에 `post`가 있기 때문에 사용자가 입력값을 수정하면, `post`가 변화하므로, 위의 useEffect안의 코드가 실행되면서 `location` 값이 다시 수정하기 전으로 계속 돌아오는 현상이 발생했습니다. 

## 해결방안
  - 현재 모든 입력값을 onChange 이벤트가 발생할 때마다 새로 만들어주고 있는 것이 큰 문제라고 판단하였습니다.
  - 해당방법을 사용하지 않고, input에 `ref` 속성을 걸어주고, 사용자가 입력을 마친 후 완료 버튼을 눌렀을 때, dom 객체의 `current.value` 속성값을 가져와서 서버에 요청 데이터를 보냄으로써 문제를 해결하였습니다.

  ```jsx
  // 작성 , 수정시 실행되는 함수
  const addPost = () => {
    ...

    // 수정모드
    if (isEdit) {
      if (boardName === "cafeBoard") {
        if (
          !titleRef.current.value ||
          !contentRef.current.value ||
          !region ||
          !detailLocationRef.current.value ||
          post.tags.length === 0
        ) {
          alertPopUp("모든 항목을 작성해 주세요!", 1200);
          return;
        }

        const cafeFormData = new FormData();
        cafeFormData.append("title", titleRef.current.value);
        cafeFormData.append("content", contentRef.current.value);
        cafeFormData.append(
          "location",
          `${region} ${detailLocationRef.current.value}`
        );
        cafeFormData.append("tag", post.tags);

        ... 
  ```
  