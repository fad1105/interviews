
```
  

{

content.map((item, index) => (

<div key={index}>

<div className="row">

<div className="col-auto scname" >

{/* <b>{item[0]}</b> */}

{/* <h5 style={{ color: headercolor, margin: "-2px", padding: "-5px" }}> {item.company}</h5> */}

<h5 style={{ color: headercolor, margin: "-2px", padding: "-5px" }}>

{item.company} | {item.role}

<span className='fntsize'>[<i>{item.tech}</i>]

&nbsp;

{/* <a className="bi-github "

style={{ textDecoration: "none", color: "black" }}

href={item.link}></a>

{

item.weblink ? (<>&nbsp;&nbsp;<a className="bi-globe2 "

style={{ textDecoration: "none", color: "black" }}

href={item.weblink}></a></>):(<></>)

} */}

</span></h5>

</div>

{/* <div className="col location " > {item.link}</div> */}

<div className="col " style={{ textAlign: "right" }}> {item.date}

</div>

</div>

<div className="row">

<div className="col fntsize">

  

</div>

<div className="col location " > </div>

</div>

<div className=" ">

<ul>

{

item.points.map((items, index) => (

<li>{items}</li>

))

}

</ul>

</div>

</div>

  

))

}
```