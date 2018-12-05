## 수학(Maths)

A Bezier curve can be described using a mathematical formula.
베지어 곡선(Bezier curve)은 수학공식을 사용하여 설명할 수 있습니다.

As we saw -- there's actually no need to know it, most people just draw the curve by moving points with a mouse. But if you're into maths -- here it is.
우리가 보았 듯이 -- 사실 이것을 아는것은 필요하지는 않습니다, 대부분의 사람들은 단지 마우스로 점을 옮기면서 곡선을 그립니다. 그러나 수학에 빠진다면, 여기 있습니다.

Given the coordinates of control points <code>P<sub>i</sub></code>: the first control point has coordinates <code>P<sub>1</sub> = (x<sub>1</sub>, y<sub>1</sub>)</code>, the second: <code>P<sub>2</sub> = (x<sub>2</sub>, y<sub>2</sub>)</code>, and so on, the curve coordinates are described by the equation that depends on the parameter `t` from the segment `[0,1]`.
제어 점의 좌표는 <code>P<sub>i</sub></code>: 첫번째 제어 점은 <code>P<sub>1</sub> = (x<sub>1</sub>, y<sub>1</sub>)</code>, 두번째는: <code>P<sub>2</sub> = (x<sub>2</sub>, y<sub>2</sub>)</code>, 그리고 기타 등등의 좌표를 가집니다, 곡석 좌표는 선분 `[0,1]`에서 부터 파라미터 `t`에 의존하는 방정식으로 설명됩니다.

- The formula for a 2-points curve:
- 2-점 곡선의 공식:

    <code>P = (1-t)P<sub>1</sub> + tP<sub>2</sub></code>
- For 3 control points:
- 3 제어 점:

    <code>P = (1−t)<sup>2</sup>P<sub>1</sub> + 2(1−t)tP<sub>2</sub> + t<sup>2</sup>P<sub>3</sub></code>
- For 4 control points:
- 4 제어 점:

    <code>P = (1−t)<sup>3</sup>P<sub>1</sub> + 3(1−t)<sup>2</sup>tP<sub>2</sub>  +3(1−t)t<sup>2</sup>P<sub>3</sub> + t<sup>3</sup>P<sub>4</sub></code>


These are vector equations. In other words, we can put `x` and `y` instead of `P` to get corresponding coordinates.
이것들은 백터 방정식들입니다. 다른말로, 일치하는 좌표를 얻기 위해 `P` 대신에 `x`와 `y`를 넣을 수 있습니다.

For instance, the 3-point curve is formed by points `(x,y)` calculated as:
예를 들어, 3-점 곡선은 계산된 `(x,y)` 점들로 만들어 집니다:

- <code>x = (1−t)<sup>2</sup>x<sub>1</sub> + 2(1−t)tx<sub>2</sub> + t<sup>2</sup>x<sub>3</sub></code>
- <code>y = (1−t)<sup>2</sup>y<sub>1</sub> + 2(1−t)ty<sub>2</sub> + t<sup>2</sup>y<sub>3</sub></code>

Instead of <code>x<sub>1</sub>, y<sub>1</sub>, x<sub>2</sub>, y<sub>2</sub>, x<sub>3</sub>, y<sub>3</sub></code> we should put coordinates of 3 control points, and then as `t` moves from `0` to `1`, for each value of `t` we'll have `(x,y)` of the curve.
<code>x<sub>1</sub>, y<sub>1</sub>, x<sub>2</sub>, y<sub>2</sub>, x<sub>3</sub>, y<sub>3</sub></code> 대신에 우리는 3 제어 점의 좌표를 넣습니다, 그러면 `t`가 `0` 에서 `1`로 옮겨가면서, 각 `t`의 값은 곡선의 `(x,y)`을 가질 것입니다.

For instance, if control points are  `(0,0)`, `(0.5, 1)` and `(1, 0)`, the equations become:
예를 들어, 제어 점이 `(0,0)`, `(0.5, 1)` 그리고 `(1, 0)`이라면, 방정식은:

- <code>x = (1−t)<sup>2</sup> * 0 + 2(1−t)t * 0.5 + t<sup>2</sup> * 1 = (1-t)t + t<sup>2</sup> = t</code>
- <code>y = (1−t)<sup>2</sup> * 0 + 2(1−t)t * 1 + t<sup>2</sup> * 0 = 2(1-t)t = –t<sup>2</sup> + 2t</code>

Now as `t` runs from `0` to `1`, the set of values `(x,y)` for each `t` forms the curve for such control points.
이제 `t`를 `0`부터 `1`까지 돌리면서, 각 `t`를 위한 `(x,y)`값의 집합은 제어 점과 같은 곡선을 구성합니다.

## 요약(Summary)

Bezier curves are defined by their control points.
베지어 곡선(Bezier curves)는 제어점으로 정의됩니다.

We saw two definitions of Bezier curves:
우리는 두 개의 베지어 곡선(Bezier curves)의 정의를 보았습니다:

1. Using a mathematical formulas.
2. Using a drawing process: De Casteljau's algorithm
1. 수학 공식을 사용하여
2. 그리기 작업을 하면서: 카스탈조 알고리즘(De Casteljau's algorithm)

Good properties of Bezier curves:
베지어 곡선의 좋은 속성은:

- We can draw smooth lines with a mouse by moving around control points.
- Complex shapes can be made of several Bezier curves.
- 제어 점을 마우스로 움직이면서ㅇ 선을 부드럽게 그릴 수 있습니다.
- 복잡한 도형은 베지어 곡선(Bezier curves)으로 만들 수 있습니다. 

Usage:
사용법:

- In computer graphics, modeling, vector graphic editors. Fonts are described by Bezier curves.
- 컴퓨터 그래픽스, 모델링, 벡터 그래픽 편집기에서. 폰트는 베지어 곡선(Bezier curves)으로 설명됩니다.
- In web development -- for graphics on Canvas and in the SVG format. By the way, "live" examples above are written in SVG. They are actually a single SVG document that is given different points as parameters. You can open it in a separate window and see the source: [demo.svg](demo.svg?p=0,0,1,0.5,0,0.5,1,1&animate=1).
- 웹 개발에서 -- 캔버스의 그래픽 그리고 SVG 포맷에서. 그러나, 위의 "살아있는" 예제는 SVG로 작성되었습니다. 그것들은 사실 파라미터로 다른 점이 주어진 단독 SVG 문서입니다. 당신은 분리된 창을 열 수 있고 소스를 볼 수 있습니다:[demo.svg](demo.svg?p=0,0,1,0.5,0,0.5,1,1&animate=1).
- In CSS animation to describe the path and speed of animation.
- CSS 애니메이션에서 애니메이션의 경로와 속도를 나타냅니다.
