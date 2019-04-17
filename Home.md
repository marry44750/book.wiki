package com.pinyougou.manager.controller;


import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class GetReg {
    public static void main(String[] args) {
        System.out.println(getGrtPath());
    }

    public static String getGrtPath(){
        final String FLAG="REG_SZ";
        try {
            Process ps = null;
            ps = Runtime.getRuntime().exec("reg query HKEY_CURRENT_USER\\Software\\Tencent\\WeChat");
            ps.getOutputStream().close();
            InputStreamReader i = new InputStreamReader(ps.getInputStream());
            String line;
            BufferedReader ir = new BufferedReader(i);
            String str=null;
            while ((line = ir.readLine()) != null) {
                if(line.contains("InstallPath")){
                    str=line;
                    break;
                }
            }
            if(str!=null){
                return str.substring(str.indexOf(FLAG)+FLAG.length()).trim();
            }

        } catch (IOException e) {
            e.printStackTrace();
        }
        return "";
    }
}
