# react-animate-tween

**react-animate-tween** is a small and easy-to-use animation library for React. It lets you smoothly animate any number in your components.

---

## Basic Usage

```javascript
import { useRef, useState } from "react";
import { Tween, Easings } from "react-animate-tween";

export default function AnimatedBox() {
  const boxRef = useRef();
  const [easing, setEasing] = useState("linear");

  const startAnimation = () => {
    const tween = new Tween();
    tween.animate({
      from: { x: 0, rotate: 0 },
      to: { x: 200, rotate: 360 },
      duration: 1000,
      easing,
      onUpdate: (data) => {
        boxRef.current.style.transform = `translateX(${data.x}px) rotate(${data.rotate}deg)`;
      },
      onComplete: () => console.log("Animation finished"),
    });
  };

  return (
    <div>
      <select value={easing} onChange={(e) => setEasing(e.target.value)}>
        {Object.keys(Easings).map((ease) => (
          <option key={ease} value={ease}>
            {ease}
          </option>
        ))}
      </select>

      <button onClick={startAnimation}>Start Animation</button>

      <div
        ref={boxRef}
        style={{ width: 50, height: 50, background: "red", marginTop: 20 }}
      />
    </div>
  );
}
```
