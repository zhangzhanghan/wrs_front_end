<template>
  <div class="dashboard-editor-container">
    <div class="head">
      <div
        class="item"
        style="width: 375px; height: 667px; border: 1px solid red"
      >
           <van-nav-bar title="管理端模板" left-text="返回" left-arrow />

        <div class="button-flex">
          <div class="background">
            <div>姓名：{{ name }}</div>
            <div>密码：{{ password }}</div>
          </div>
          <!-- <van-button type="primary" :style="{width: `${width}px` }">按钮组件DEMO</van-button> -->
          <van-button class="save" type="info" @click="addFunc()"
            >保存模板</van-button
          >
          <van-button class="save" type="info" @click="updateFunc()"
            >更新模板</van-button
          >
        </div>
      </div>

      <div
        class="item"
        style="width: 375px; height: 667px; border: 1px solid red"
      >
        <van-nav-bar title="移动端模板" left-text="返回" left-arrow />
        <!-- <van-button class="save" type="info" @click="reset()">重置</van-button> -->
        <van-button class="save" type="info" @click="searchFunc()"
          >查询管理端模板</van-button
        >
        <div v-if="display" class="button-flex">
          <div class="background">
            <div>姓名：{{ nameMobile }}</div>
            <div>密码：{{ passwordMobile }}</div>
          </div>
          <!-- <van-button type="primary" :style="{width: `${width}px` }">按钮组件DEMO</van-button> -->
        </div>
      </div>
    </div>
    <div class="flex">
      <el-button type="primary" @click="addFunc()"
        >增加一条记录(用户名：张三， 密码：123456)</el-button
      >
      <el-button type="primary" @click="delFunc()"
        >删除一条记录(用户名：张三， 密码：123456)</el-button
      >
      <el-button type="primary" @click="updateFunc()"
        >修改一条记录(用户名：张三， 密码：123456)</el-button
      >
      <el-button type="primary" @click="searchFunc()"
        >查询记录(用户名：张三， 密码：123456)</el-button
      >
    </div>
    <div>执行结果：</div>
    <div v-for="(item, index) in list" :key="index">
      {{ item.name + " " + item.password }}
    </div>
    <van-field v-model="name" label="姓名" />
  </div>
</template>

<script>
import PanelGroup from "./dashboard/PanelGroup";
import { add, del, update, search } from "@/api/test.js";

export default {
  name: "Index",
  components: {
    PanelGroup,
  },
  data() {
    return {
      list: [{ name: "张三" }, { name: "李四" }, { name: "王五" }],
      width: 90,
      name: "李四",
      password: "123456",
      nameMobile: "",
      passwordMobile: "",
      display: false,
    };
  },
  methods: {
    addFunc() {
      console.log("addFunc方法调用");
      add(this.name, this.password).then((res) => {
        console.log("res", res);
      });
    },
    delFunc() {
      console.log("delFunc方法调用");
      del().then((res) => {
        console.log("res", res);
      });
    },
    updateFunc() {
      console.log("updateFunc方法调用");
      update(this.name, this.password).then((res) => {
        console.log("res", res);
      });
    },
    searchFunc() {
      console.log("searchFunc方法调用");
      search(this.name, this.password).then((res) => {
        console.log("res", res);
        this.display = true;
        this.nameMobile = res[0].name;
        this.passwordMobile = res[0].password;
        console.log(" this.nameMobile", this.nameMobile);
      });
    },
    reset() {
      this.display = false;
    },
  },
};
</script>

<style lang="scss" scoped>
.dashboard-editor-container {
  padding: 32px;
  background-color: rgb(240, 242, 245);
  position: relative;

  .head {
    display: flex;

    .item {
      margin-left: 30px;

      .background {
        margin-top: 20px;
        background-color: aquamarine;
      }

      .save {
        margin-top: 50px;
        width: 100%;
      }
    }
  }

  .flex {
    display: flex;
    flex-direction: column;

    .el-button + .el-button {
      margin-left: 0;
    }

    .el-button--primary {
      margin-top: 10px;
    }
  }

  .button-flex {
    display: flex;
    flex-direction: column;
  }
}
</style>
