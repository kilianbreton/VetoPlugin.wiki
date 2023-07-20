## Fixes : 
- Change list default position (-75,70)
- Change list default style (BgWindow2)
- Check if veto is already started before a new veto

## Add : 
- New settings (list size and style, allow logs, allow non-admin to start the veto)
- New command : /startveto (if non-admin allowed) 
- Button on the right to start the veto (if non-admin allowed) 
- Logs result of the veto in Json (if logs allowed)
- Display wich team ban/pick
- Random ban/pick button
- New callback for other plugins to return the result of the veto (Json)

## Examples : 
Json example : 
```json
[
    {
        "map": "_WZAD2v91swisGJIaYmHk27KYTa",
        "type": "ban",
        "team": "B"
    },
    {
        "map": "V8xaJ3GIJfVXVbVShm0_buNi56d",
        "type": "ban",
        "team": "A"
    },
    {
        "map": "q2f8_NHO2d5PGTYWwDP7bbMgGjk",
        "type": "ban",
        "team": "A"
    },
    {
        "map": "26MWwmGANIubnSYaJFdjRM31ayl",
        "type": "ban",
        "team": "B"
    },
    {
        "map": "s6g5DPiToDrSUBBX4W5F6gXNyVc",
        "type": "ban",
        "team": "B"
    },
    {
        "map": "z3XGyje__fD0oGfuYchlZAqr9E1",
        "type": "ban",
        "team": "B"
    },
    {
        "map": "2C6NgyJjfmei90A7hMrKyR3KByd",
        "type": "pick",
        "team": "B"
    },
    {
        "map": "HhkSWp9Hjli8_U4NW4PbSuly2Kg",
        "type": "pick",
        "team": "A"
    },
    {
        "map": "OKLTiSG3vU3jh1kanuW07j3Dle6",
        "type": "pick",
        "team": "B"
    }
]
```
̉![Veto settings](https://i.ibb.co/nnC378S/veto-Param.png)

![Veto list](https://i.ibb.co/kJ1xdjy/vetoList.png)