```
import {useEffect, useState} from 'react'
import { io } from 'socket.io-client'
import styled from 'styled-components';

const Wrapper = styled.div`
  width: 100%;
  height: 100vh;
  display: flex;
  justify-content:center;
  align-items:center;
`

const Window = styled.div`
  width: 1200px;
  height: 600px;
  background: white;
  color:black;
  position: relative;
`

type Locate = {
  x: number,
  y: number,
}

const Ball = styled.div<Locate>`
  position: absolute;
  width:50px;
  height:50px;
  border-radius: 50%;
  background:blue;
  left: ${props=>(props.x.toString()) + "px"};
  top: ${props=>(props.y.toString()) + "px"};
`

const socket = io('http://10.15.7.5:3000/game', { transports: ['websocket'] });

const Socket = () => {
  const [ballX, setballX] = useState(0);
  const [ballY, setballY] = useState(0);

  const keyPressHandler = (e : any) => {
      console.log(e.key);
      socket.emit("move", e.key);
  };

  useEffect(() => {
        addEventListener("keypress", keyPressHandler);
    }, []);

  useEffect(()=>{
    socket.on("draw", (data)=>{
      const ballObj = data.ball;
      console.log(ballObj);
      if (ballObj) {
        setballX(data.ball.x);
        setballY(data.ball.y);
      }
    })
  }, [socket])

  return (
    <Wrapper>
    <Window>
      <Ball x={ballX} y={ballY}></Ball>
      <div>Socket</div>
    </Window>
    </Wrapper>
  )
}

export default Socket
```