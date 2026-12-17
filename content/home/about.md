+++
widget = "blank"
headless = true
active = true
weight = 10

title = ""
subtitle = ""

[design]
  # Choose how many columns the section has. Valid values: 1 or 2.
  columns = "1"

[design.spacing]
  padding = ["40px", "0", "25px", "0"]

+++

<style>

/* 🔹 Global fix: reduce spacing between all sections */

::-moz-selection {
   background: #FDEEC9;
   /* color: #fff; */
}
::selection {
   background: #FDEEC9;
   /* color: #fff; */
}

body{
  font-size: 14pt;
  margin-left: 12%;
  margin-right: 12%;
}

img {
    float: left;
    width: 288px;
    margin-right: 40px;
    margin-top: 35px;
    margin-bottom: 10px;
}

.br {
  line-height: 70%;
}

#intro {
  font-size: 14pt;
  margin-left: 328px;
  margin-right: 5%;
  text-align: justify; 
}

.ref {
  /* color: #546447; /*  #AB6F55*/
}

.section {
  font-size: 25pt;
  font-weight: 500;
  margin-bottom: 7px;
}

.divider {
   border: 0;
   border-top: 1.5px solid #DAD8C9;
   background: none;
   margin-top: 0;
}

a {
      -webkit-transition: color 0s; /* For Safari 3.0 to 6.0 */
      transition: color 0s; /* For modern browsers */
  }
a:hover {
  text-decoration: none;
  color: #01796F !important;
}


.profile-photo {
  float: left;
  width: 288px;
  margin-right: 40px;
  /* margin-bottom: 5px; */
  text-align: center; /* centers icons under the image */
}

.profile-photo img {
  width: 100%;
  display: block;
}

.profile-icons {
  margin-top: 10px;
}

.profile-icons a {
  font-size: 22px;
  margin: 0 10px;
  color: inherit;
  text-decoration: none;
}

.profile-icons a:hover {
  color: #01796F;
}

/*1410 - 1100*/
/* @media only screen and (max-width: 1410px) {
  .profile-photo {
    margin-bottom: 200px;
  }
} */

/* @media only screen and (max-width: 1100px) {
  .profile-photo {
    margin-bottom: 10px;
  }
} */

@media only screen and (max-width: 1200px) {
  #intro {
    margin-left: 0px;
  }
}

@media only screen and (max-width: 768px) {
 .profile-photo {
   float: middle;
   width: 100%;
   /* padding-right: 10%; */
   /* padding-left: 10%;  */
   padding-bottom: 10px;
 } 
 body {
  font-size: 11pt;
  /* text-align:center; */
  margin-left: 0%;
  margin-right: 0%;
 }
 #intro {
  font-size: 11pt;
  margin-left: 0px;
  margin-right: 0px;
 }
 .section {
  font-size: 18pt;
 }
}


</style>

<div class="profile-photo">
  <img src="uploads/pp.jpg" alt="Thanh-Long V. Le">

  <div class="profile-icons">
    <a href="mailto:thanhlongtdk2000@gmail.com" title="Email">
      {{< icon name="envelope" pack="fas" >}}
    </a>
    <a href="https://www.linkedin.com/in/bltnynk/" title="LinkedIn">
      {{< icon name="linkedin-in" pack="fab" >}}
    </a>
    <a href="https://scholar.google.com/citations?user=XjoR4p4AAAAJ&hl=en" title="Google Scholar">
      {{< icon name="graduation-cap" pack="fas" >}}
    </a>
    <a href="https://x.com/lvtlong0102" title="X">
      {{< icon name="twitter" pack="fab" >}}
    </a>
    <a href="uploads/long_cv.pdf" title="CV" target="_blank">
      {{< icon name="file-lines" pack="fas" >}}
    </a>
  </div>
</div>

## **Thanh-Long V. Le (Lê Viết Thanh Long)**

<div id='intro'>
Hey there! Glad to have you here. Call me <b>Long</b> for short 😆.
<div class='br'><br></div>

I am a M.S. student at <a class='ref' href="https://gsai.kaist.ac.kr/">KAIST AI</a>, co-advised by <a class='ref' href="https://mli.kaist.ac.kr/people/">Eunho Yang</a> and <a class='ref' href="https://laiviet.github.io/">Viet Lai</a>. I spent the summer of 2026 as a Research Scientist Intern at Adobe. I am also a visiting researcher at EPFL, working under the supervision of  <a class='ref' href="https://brbiclab.epfl.ch/">Maria Brbić</a>. Previously, I received my B.S. degree in Computer Science at <a class='ref' href="https://www.kaist.ac.kr/en/">KAIST</a>, advised by <a class='ref' href="https://sites.google.com/site/wewantsj/">Sung-Ju Lee</a>.

My research centers on <b>large language models (LLMs)</b>, with an emphasis on improving their reasoning abilities through <b>reinforcement learning</b> and other <b>post-training</b> techniques. Recently, I have also begun exploring generative modeling, with a current focus on <b>applying reinforcement learning to diffusion and flow models</b>. <b>I am looking for PhD opportunities, starting in 2027 Fall.</b>

Outside of research, I’m deeply passionate about cinema and photography (but not a pro by any means!).



<div class="contact-clear"></div>
</div>
<!-- [{{< icon name="file" pack="fas" >}} CV](uploads/CV_YewonKim.pdf) -->
