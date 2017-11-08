`public List selectAll(T object) {
        //初始化字符串
        StringBuffer stringBuffer = new StringBuffer("select * from ");
        //创建对象的容器list集合
        list = new ArrayList();
        //获取类的类
        Class clazz=object.getClass();
        //获取到类的名字处理拼接sql语句
        sql = stringBuffer.append(clazz.getSimpleName()).toString().toLowerCase();
        try {
            preparedStatement = JdbcUtil.getInstance().getConnection().prepareStatement(sql);
            resultSet = preparedStatement.executeQuery();
            while (resultSet.next()) {
                //利用反射获得对象
                Object o=clazz.newInstance();
                get(o);
                int i=1;
                //遍历map集合
                for (Map.Entry<String, String> entry : map.entrySet()) {
                    if ("int".equals(entry.getValue())) {
                        //利用发射获取实体类中的set方法
                        Method m = clazz.getMethod(getSet(entry.getKey()), int.class);
                        //执行方法
                        m.invoke(o, resultSet.getInt(i));
                        System.out.println(getSet(entry.getKey()));
                        //从结果集中想要获取列值需要一个计数器如果查到的是本列加一
                        i++;
                    }
                    if ("String".equals(entry.getValue())) {
                        Method m = clazz.getMethod(getSet(entry.getKey()), String.class);
                        m.invoke(o, resultSet.getString(i));
                        System.out.println(getSet(entry.getKey()));
                        i++;
                    }
                }
                list.add(o);
            }
        } catch (SQLException e) {
            e.printStackTrace();
        } catch (IllegalAccessException e) {
            e.printStackTrace();
        } catch (InstantiationException e) {
            e.printStackTrace();
        } catch (NoSuchMethodException e) {
            e.printStackTrace();
        } catch (InvocationTargetException e) {
            e.printStackTrace();
        }
        return list;
    }
    /*
    * 根据属性名拼接set方法字符串*/
    public static String getSet(String str){

        return "set" + str.substring(0,1).toUpperCase()+str.substring(1);
    }
    public static void get(Object object) {
        Class clazz = object.getClass();
        // 获取实体类的所有属性，返回Field数组
        Field[] fields = clazz.getDeclaredFields();
        for (Field field : fields) {
            System.out.print(field.getName()+"  ");
            String type = field.getGenericType().toString();
            /*如果是String听会带有class java.lang.String截取再放入map中，其他直接放入
            * 把属性名作为键，属性类型作为值*/
            if ("class java.lang.String".equals(type)) {
                int index=type.lastIndexOf(".");
                map.put(field.getName(), type.substring(index + 1));
            }else{
                map.put(field.getName(), field.getGenericType().toString());
            }
        }
    }`