앞서 정점 버퍼에 대한 내용을 본 다음에 진행하시길 바랍니다.
정점 버퍼만 사용하는 경우, 단순한 사각형을 그리기 위해서 정점을 6개나 사용해야 합니다.
폴리곤이 복잡해지는 경우, 중복되는 정점의 수는 휠씬 더 많아 질 것입니다.
이와 같은 불합리한 상황을 개선하기 위해 사용하는 것이 index buffer 입니다.

index buffer 또한, 이름에서 알 수 있듯이 버퍼에 저장하는 값이기에 정점 버퍼와 유사한 방법으로 생성합니다.

1. D3D11_BUFFER_DESC 구조체를 이용하여 세부 사항을 결정합니다.
    * BindFlags 값을 D3D11_BIND_INDEX_BUFFER로 지정하는 것 외에 큰 차이점은 없습니다.
2. D3D11_SUBRESOURCE_DATA 구조체를 이용하여 초기화할 인덱스의 정보를 전달합니다.
3. CreateBuffer 함수를 사용하여 버퍼를 생성합니다.

여기까지는 매우 동일합니다.

##ID3D11DeviceContext::IASetIndexBuffer 함수##
* IASetVertexBuffers 함수와 유사한 역할을 수행합니다.
* index buffer를 파이프라인에 묶어줍니다.

```C++
virtual void STDMETHODCALLTYPE IASetIndexBuffer(
    /* [annotation] */ 
    _In_opt_  ID3D11Buffer *pIndexBuffer,
    /* [annotation] */ 
    _In_  DXGI_FORMAT Format,
    /* [annotation] */ 
    _In_  UINT Offset
) = 0;
```

* pIndexBuffer
    * 인덱스 버퍼의 주소를 전달해줍니다.
* Format
    * 각 인덱스의 형식을 뜻합니다.
    * 예를 들어 unsigned int를 사용하여 인덱스를 지정하는 경우 DXGI_FORMAT_R32_UINT 값을 지정하면 됩니다.
    * D3D11_BUFFER_DESC.BandWidth 에 지정한 크기와 일치하도록 신경써주어야 합니다.
* Offset
    * 인덱스를 읽기 시작할 위치를 지정합니다.

##ID3D11DeviceContext::DrawIndexed 함수##
* 인덱스를 이용하는 경우 Draw 함수가 아니라 DrawIndexed 함수를 사용해야 합니다.

```C++
virtual void STDMETHODCALLTYPE DrawIndexed(
    /* [annotation] */ 
    _In_  UINT IndexCount,
    /* [annotation] */ 
    _In_  UINT StartIndexLocation,
    /* [annotation] */ 
    _In_  INT BaseVertexLocation
) = 0;
```

* IndexCount
    * draw 함수에 사용할 인덱스의 갯수입니다.
* StartIndexLocation
    * 사용할 첫 인덱스의 위치입니다.
* BaseVertexLocation
    * 정점들을 가져오기 전에, 해당 호출에서 사용할 색인들에 더해지는 정수 값입니다.

이러한 매개변수들은, 하나의 정점버퍼를 사용하여 여러 폴리곤을 그리는데 아주 유용합니다.
